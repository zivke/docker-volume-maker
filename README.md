# docker-volume-maker

Throwaway stack for seeding/editing a Docker named volume through a web UI, so a
different, unrelated container can consume that volume afterward.

Runs [filebrowser](https://filebrowser.org) with authentication disabled,
mounted at the volume root. Deploy it, edit files in the browser, delete the
stack, done — the volume survives because Compose only manages the
`volume-maker` container, not the volume's contents.

## Usage

1. Copy `.env.example` to `.env` (or set the same two variables as stack
   variables in Portainer):
   - `VOLUME_NAME` — required, exact name of the volume to create/edit.
   - `PORT` — optional, host port for the web UI (default `8080`).
2. Deploy: `docker compose up -d` (or paste `docker-compose.yml` into a
   Portainer stack and supply the env vars there).
3. Browse to `http://<host>:<port>` and create/edit files. No login is
   required.
4. When done, remove the stack/container — **leave "remove volumes"
   unchecked** in Portainer (or don't pass `-v` to `docker compose down`).
   The named volume (`VOLUME_NAME`) persists.
5. Mount that same volume name in whatever container needs the files.

## Notes

- `VOLUME_NAME` has no default — deploying without it fails fast instead of
  silently creating an unnamed/misnamed volume.
- filebrowser's own settings/database are not persisted (no volume mounted
  for `/config` or `/database`), so every fresh deployment re-bootstraps with
  auth disabled. Don't reuse this container long-term — it's meant to be
  created, used, and deleted per volume.
- No auth and no TLS — only deploy this on a trusted network.
- Runs with `network_mode: host` instead of a published `ports:` mapping.
  This is required on umbrelOS: Portainer there runs its own
  Docker-in-Docker engine that writes NAT rules to iptables-legacy while the
  host's actual forwarding path is nftables, so published ports silently
  never reach the LAN (curl from the Umbrel host itself still works, but
  that's not evidence the port is reachable externally — those connections
  never go through NAT). Host networking needs no NAT rule and sidesteps the
  split.
  - Trade-off: no port-collision protection — the container can bind any
    port on the Umbrel host, colliding with other apps present or future.
    Pick a high, uncommon `PORT` and note it somewhere as claimed.
  - Verify after deploying:
    `sudo ss -tlnp | grep :<port>` on the Umbrel host should show the port
    bound directly by filebrowser (not `docker-proxy` — there is no proxy
    in host-networking mode).

## Donations

[DONATE NOW!](https://github.com/zivke/.github/blob/main/DONATE.md)
