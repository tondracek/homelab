# Homelab conventions

- Give each independently deployable stack its own `stacks/<name>/compose.yaml` and use the directory name as its Compose project name.
- Keep Compose definitions in Git. Apply changes through the checkout and use Dockge to operate stacks without editing their definitions in the UI.
- Keep secrets in ignored local files and persistent production data under `/srv/homelab`. The Debian amd64 checkout lives at `/opt/homelab`.
- Use matching absolute stacks paths on the Linux Docker host and in Dockge. Treat access to Dockge and its Docker socket as administrative access.
- Obtain explicit authorization before connecting to or deploying to production.
