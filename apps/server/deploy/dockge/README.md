# Last Light on Dockge, with Tailscale

Runs the published images as one Dockge stack. The dashboard is reachable only
from your tailnet; Tailscale Funnel exposes just the GitHub webhook path.

| URL | Who can reach it |
| --- | --- |
| `https://lastlight.<tailnet>.ts.net/admin` | your tailnet |
| `https://lastlight.<tailnet>.ts.net:8443/webhooks/github` | the internet |

Needs Docker Engine 26+ and Compose 2.23.1+ (including the Compose inside the
Dockge container). In a Proxmox LXC, enable the `nesting` and `keyctl` features.
The agent controls the Docker daemon, so it can control every other container
on the same host.

## 1. Tailscale

1. In the admin console under DNS, enable MagicDNS and HTTPS certificates.
2. In the access controls, allow Funnel:
   `"nodeAttrs": [{ "target": ["autogroup:member"], "attr": ["funnel"] }]`.
   If the auth key applies a tag, target that tag instead.
3. Create an auth key (not ephemeral).

## 2. Stack files

The directory must be named `lastlight` inside Dockge's stacks directory:

```
/opt/stacks/lastlight/
├── compose.yaml
├── .env                  # from stack.env.example
└── instance/
    ├── config.yaml       # from config.yaml.example
    └── secrets/
        ├── .env          # from secrets.env.example, chmod 600
        └── app.pem       # GitHub App private key, chmod 600
```

## 3. GitHub App

Create it at <https://github.com/settings/apps/new>:

- Webhook URL: the `:8443/webhooks/github` address above. Secret: `WEBHOOK_SECRET`.
- Repository permissions, read and write: Contents, Issues, Pull requests,
  Checks, Workflows. Read: Commit statuses, Actions, Metadata.
- Events: Issues, Issue comment, Pull request, Pull request review, Check run,
  Check suite, Repository.

Generate a private key, then install the App on selected repositories only.

## 4. Model provider and repositories

`config.yaml.example` runs every model call through an
[OpenCode Go](https://opencode.ai/docs/console/go/) subscription (GLM-5.3, with
GLM-5.3-Flash for the cheap steps). Put the key in `OPENCODE_GO_API_KEY`. For
Anthropic instead, set `ANTHROPIC_API_KEY` and drop the `providers` and `models`
blocks.

The example also requires approval for each repository, so nothing runs until you
add one to `managedRepos` (then restart `agent`) or approve it in the dashboard.
An approved repository gets reviews, issue triage and scheduled scans by default.

Known issue: GLM-5.3 sometimes replies with its review instead of writing
`findings.json`. The run then fails at `post-review` and nothing is posted; the
half-hourly review sweep can pick the PR up again.

## 5. Start and check

Deploy the stack in Dockge, then:

```bash
curl http://127.0.0.1:8644/health        # on the Docker host
curl -i -X POST -d '{}' https://lastlight.<tailnet>.ts.net:8443/webhooks/github  # 401
```

## Updating

Compare `apps/server/docker-compose.yml` between the two releases, carry any
service changes into `compose.yaml`, set `LASTLIGHT_TAG`, and redeploy. After
changing a value in `instance/secrets/.env`, redeploy and restart
`model-gateway`, which reads its keys only at startup.
