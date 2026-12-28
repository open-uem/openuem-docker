# OpenUEM on Unraid

Unraid Community Applications XML templates for the full OpenUEM stack.

## Install (one-time setup)

1. Create the shared docker network (Terminal on your Unraid box):

   ```bash
   docker network create openuem
   ```

2. Install the containers **in this order** (Docker → Add Container → template XMLs from this directory):

   | # | Container | Notes |
   |---|-----------|-------|
   | 1 | `OpenUEM-DB` | PostgreSQL 17, keep autostart ON |
   | 2 | `OpenUEM-Certs` | One-shot bootstrap — generates the CA, all certificates and `nats.cfg`. **Do not enable autostart.** Start it, watch the log until it exits successfully |
   | 3 | `OpenUEM-OCSP` | OCSP responder |
   | 4 | `OpenUEM-NATS` | message bus |
   | 5–7 | `OpenUEM-Notification-Worker`, `OpenUEM-CertManager-Worker`, `OpenUEM-Agents-Worker` | background workers |
   | 8 | `OpenUEM-Console` | web UI at `https://<unraid-ip>:1323` |

3. Before starting the console, set `JWT_KEY` to a random 32+ character string and consider changing the default `openuem` DB password (use the same value in every template's `DATABASE_URL` / `POSTGRES_PASSWORD`).

## Notes

- All containers live on the custom `openuem` bridge network and resolve each other by container name — no extra DNS needed.
- Appdata lives under `/mnt/user/appdata/openuem/` (postgres data, jetstream, generated certificates, nats config).
- `OpenUEM-Certs` is a one-shot init container. Re-run it only when regenerating certificates.
- These templates mirror `compose.base.yml` 1:1 — environment variables, ports and volume mounts.
