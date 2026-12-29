# Homelab

- On Debian, create the `stacks/` directory in the checkout if it is missing.
- In `dockge/`, copy `.env.example` to `.env` and set `STACKS_DIR` to the absolute path of that directory.
- Run `docker compose up -d --wait` from `dockge/`.
- Forward port 5001 over SSH, open [Dockge](http://localhost:5001), and create an admin account.
