# Homelab conventions

- Use Docker named volumes for internal application data and bind mounts for shared user data.
- Configure deployment-specific host paths and secrets in ignored `.env` files.
- Use the same absolute `STACKS_DIR` on the Debian Docker host and in Dockge. Treat access to Dockge and its Docker socket as administrative access.
- Obtain explicit authorization before connecting to or deploying to production.
