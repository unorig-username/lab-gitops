# lab-gitops

GitOps config for a small single-node k3s lab. Argo CD watches this repo and applies everything under `apps/`.
The repo is public and generic: it holds no secrets, addresses, or private hostnames.

## Layout

- `bootstrap/`: one-time install files (Argo CD values, the `root` Application).
- `apps/`: one Argo `Application` per file; `root` picks up anything added here.
- `pending-apps/`: Applications whose Secrets do not exist yet. `root` does not read this folder; move a file to `apps/` to deploy it.
- `platform/cloudflared/`: Cloudflare Tunnel, the only way in from the internet.
- `apps-src/sitewatch/`: sitewatch and its changedetection.io instance.
- `scripts/`: helpers run by hand (not applied by Argo).

## Bootstrap

Argo CD chart `argo/argo-cd` pinned at `10.20.12`.

```sh
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace \
  -f bootstrap/argocd-values.yaml --version 10.20.12
kubectl apply -f bootstrap/root-app.yaml
```

After that, `apps/argocd.yaml` makes Argo manage its own Helm release from the same values file.

## UI

No ingress. Use a port-forward and open https://localhost:8080:

```sh
kubectl -n argocd port-forward svc/argocd-server 8080:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

## sitewatch

sitewatch watches websites for changes with [changedetection.io](https://github.com/dgtlmoon/changedetection.io) and keeps a verifiable archive of the watched pages: a [browsertrix-crawler](https://github.com/webrecorder/browsertrix-crawler) WACZ per capture, hashed, OpenTimestamps-stamped, copied to object storage and submitted to the Wayback Machine. It also serves a status page, a replay viewer and an MCP endpoint.

Nothing listens on a public port. Cloudflare Tunnel (`platform/cloudflared`) carries four hostnames, each behind Cloudflare Access:

| Hostname | Service |
|---|---|
| `watch.example.com` | changedetection.io (`changedetection:5000`), no password of its own |
| `archive.example.com` | sitewatch status page (`sitewatch-app:8080`); `/notify` answers 404 at the tunnel |
| `replay.example.com` | sitewatch replay, its own origin (`sitewatch-app:8080`) |
| `mcp.example.com` | sitewatch MCP endpoint, its own Access application (`sitewatch-app:8080`) |

The archive CronJob runs hourly at :17 and crawls only the captures that are due, one crawl per capture. Everything sitewatch keeps lives on the data disk under `/srv/data/sitewatch/` as hostPath volumes (Retain): `changedetection` and `runs`. The crawl's working space is a per-pod emptyDir (50Gi) whose ephemeral-storage limit bounds what a hijacked crawl can write; it goes with the pod, and the crawl never mounts `runs`.

The `fixity` CronJob runs weekly (Sunday 04:30 America/Chicago). It re-hashes every kept WACZ against the sha256 recorded when it was sealed, writes `runs/fixity.json`, emails through `apprise` on any missing or mismatched file and when the data disk passes 50% and 80% use. It holds no Secret other than the optional Apprise URL and may only reach HTTPS on the public internet.

"Archive now" lets `sitewatch-app` create Jobs from that CronJob. The ValidatingAdmissionPolicy `sitewatch-archive-job` (`apps-src/sitewatch/admission-policy.yaml`) only admits Jobs from that service account that are the CronJob's own Job: same containers, images, command, args, env, mounts and volumes (plan and seal may add `ARCHIVE_URLS`, `ARCHIVE_ALL` and `WAYBACK_FORCE`), labels and owner. Its expected values are generated from the CronJob: after any change to `archive-cronjob.yaml` run `uv run --with pyyaml scripts/sitewatch-admission-expected.py` (`--check` fails if stale), or "Archive now" is refused.

### Secrets

Not in git. Each is created from files with `--from-file`; the key names below are what the manifests read.

| Namespace | Secret | Keys |
|---|---|---|
| `cloudflared` | `tunnel-credentials` | `credentials.json` |
| `cloudflared` | `cloudflared-config` | `config.yaml` (tunnel config: tunnel ID, the four hostnames and their Access team and audiences; see below) |
| `sitewatch` | `sitewatch-hosts` | `public_base_url`, `replay_base_url`, `mcp_base_url`, `watch_base_url` (e.g. `https://archive.example.com`) |
| `sitewatch` | `cf-access` | `team_domain`, `aud`, `mcp_aud` |
| `sitewatch` | `form-secret` | `form_secret` |
| `sitewatch` | `cd-api-key` | `cd_api_key` |
| `sitewatch` | `internal-token` | `token` (at least 32 characters; app and archive Job) |
| `sitewatch` | `ia-keys` | `ia_access`, `ia_secret` |
| `sitewatch` | `r2` | `r2_account_id`, `r2_access_key`, `r2_secret_key` |
| `sitewatch` | `healthchecks` | `hc_ping_url` |
| `sitewatch` | `apprise` | `apprise_url` (optional; seal skips email without it) |

```sh
S=~/.secrets/sitewatch
kubectl -n cloudflared create secret generic tunnel-credentials --from-file=credentials.json=$S/credentials.json
kubectl -n cloudflared create secret generic cloudflared-config --from-file=config.yaml=$S/cloudflared-config.yaml
kubectl -n sitewatch create secret generic sitewatch-hosts --from-file=public_base_url=$S/public_base_url \
  --from-file=replay_base_url=$S/replay_base_url --from-file=mcp_base_url=$S/mcp_base_url --from-file=watch_base_url=$S/watch_base_url
kubectl -n sitewatch create secret generic cf-access \
  --from-file=team_domain=$S/cf_team_domain --from-file=aud=$S/cf_aud --from-file=mcp_aud=$S/cf_mcp_aud
openssl rand -hex 32 > $S/form_secret
kubectl -n sitewatch create secret generic form-secret --from-file=form_secret=$S/form_secret
kubectl -n sitewatch create secret generic cd-api-key --from-file=cd_api_key=$S/cd_api_key
openssl rand -hex 32 > $S/internal_token
kubectl -n sitewatch create secret generic internal-token --from-file=token=$S/internal_token
kubectl -n sitewatch create secret generic ia-keys --from-file=ia_access=$S/ia_access --from-file=ia_secret=$S/ia_secret
kubectl -n sitewatch create secret generic r2 --from-file=r2_account_id=$S/r2_account_id \
  --from-file=r2_access_key=$S/r2_access_key --from-file=r2_secret_key=$S/r2_secret_key
kubectl -n sitewatch create secret generic healthchecks --from-file=hc_ping_url=$S/hc_ping_url
kubectl -n sitewatch create secret generic apprise --from-file=apprise_url=$S/apprise_url
```

Files must not end in a newline that the app would read as part of the value (`printf %s`, not `echo`).

`cloudflared-config.yaml` has this shape (one `originRequest.access` per host; the MCP host uses the MCP application's audience). `protocol: http2` because QUIC packets exceed the flannel VXLAN MTU ("message too long"):

```yaml
tunnel: <tunnel uuid>
credentials-file: /etc/cloudflared/creds/credentials.json
protocol: http2
ingress:
  - hostname: watch.example.com
    service: http://changedetection.sitewatch.svc:5000
    originRequest:
      access: {required: true, teamName: <access team>, audTag: [<app aud>]}
  - hostname: archive.example.com
    path: ^/notify
    service: http_status:404
    originRequest:
      access: {required: true, teamName: <access team>, audTag: [<app aud>]}
  - hostname: archive.example.com
    service: http://sitewatch-app.sitewatch.svc:8080
    originRequest:
      access: {required: true, teamName: <access team>, audTag: [<app aud>]}
  - hostname: mcp.example.com
    service: http://sitewatch-app.sitewatch.svc:8080
    originRequest:
      access: {required: true, teamName: <access team>, audTag: [<mcp aud>]}
  - hostname: replay.example.com
    service: http://sitewatch-app.sitewatch.svc:8080
    originRequest:
      access: {required: true, teamName: <access team>, audTag: [<app aud>]}
  - service: http_status:404
```

### Going live

1. On the node: `sudo install -d -o 10001 -g 10001 /srv/data/sitewatch/changedetection /srv/data/sitewatch/runs`.
   Also load the crawl and browser AppArmor profiles: `for p in sitewatch-crawl sitewatch-browser; do sudo install -m 644 node/apparmor/$p /etc/apparmor.d/ && sudo apparmor_parser -r /etc/apparmor.d/$p; done`.
2. Create the tunnel (`cloudflared tunnel create sitewatch-lab`, `cloudflared tunnel route dns` for the four hostnames) and the Access applications.
3. Create the namespaces first so the Secrets have somewhere to go: `kubectl apply -f platform/cloudflared/namespace.yaml -f apps-src/sitewatch/namespace.yaml`.
4. Create every Secret above except `cd-api-key`.
5. `git mv pending-apps/cloudflared.yaml apps/`, commit, push. Check the tunnel is healthy.
6. `git mv pending-apps/sitewatch.yaml apps/`, commit, push. changedetection and the browser start; `sitewatch-app` waits (CreateContainerConfigError) until `cd-api-key` exists.
7. In changedetection (`watch.example.com`), generate the API key, save it to `$S/cd_api_key`, create `cd-api-key`. `sitewatch-app` then starts on its own.
8. Test with `kubectl -n sitewatch create job dry1 --from=cronjob/archive`.
