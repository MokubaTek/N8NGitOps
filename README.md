# n8n with Tailscale

Docker Compose deployment of n8n reachable through a Tailscale sidecar. The
stack does not publish any ports on the VPS; reach n8n from a device connected
to the same tailnet at `http://<TS_HOSTNAME>:5678`.

Traffic to this HTTP endpoint is carried over Tailscale's encrypted tailnet.
The n8n secure-cookie setting is disabled for this private HTTP endpoint. Do not
expose port 5678 publicly or use this configuration outside the tailnet.

## Configure

1. Create a Tailscale auth key in the Tailscale admin console. Use an
   appropriately restricted reusable key, since Tailscale state is persisted
   between container restarts.
2. Copy `.env.example` to `.env` for local Compose use. Never commit `.env` or
   paste the auth key into a tracked file.
3. Set `TS_AUTHKEY` and `TS_HOSTNAME`. Replace `your-tailnet.ts.net` in
   `N8N_HOST`, `WEBHOOK_URL`, and `N8N_EDITOR_BASE_URL` with the actual
   MagicDNS name of the Tailscale node. The URLs should include port `5678`.
   Set `GENERIC_TIMEZONE` to the timezone used by your workflows.

For Arcane, connect the Git repository and deploy `compose.yaml`. Add the same
variables through Arcane's stack/environment settings, keeping `TS_AUTHKEY`
as a secret. Do not upload `.env` to the repository.

## Run with Docker Compose

```sh
docker compose --env-file .env up -d
```

Open the configured MagicDNS URL from a device on your tailnet. The first n8n
visit will prompt you to create the owner account.

## Persistence and updates

Compose stores n8n data and Tailscale identity in the `n8n_data` and
`tailscale_state` named volumes. Back up these volumes before upgrading or
migrating the deployment. Set `N8N_VERSION` to a specific n8n version for
controlled production upgrades; `latest` is provided as a starter default.

The VPS Docker host must provide `/dev/net/tun` and allow the `NET_ADMIN` and
`NET_RAW` capabilities for the Tailscale container.
