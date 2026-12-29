# Homelab

Each directory under `stacks/` is an independent Docker Compose project. Run Compose from that directory and use its name as the project name. The `management` stack runs [Dockge 1.5.0](https://github.com/louislam/dockge/releases/tag/1.5.0).

If upgrading from `HOMELAB_DATA_DIR`, stop Dockge and copy the entire old `dockge` directory to `<APPDATA_ROOT>/management/dockge` before recreating the container. An empty directory starts a fresh instance.

## Windows 11 and Docker Desktop

Use the Linux containers engine. From the repository root in PowerShell, run:

```powershell
$env:DOCKGE_STACKS_SOURCE = (Resolve-Path .\stacks).Path.Replace('\', '/')
$env:APPDATA_ROOT = (Join-Path (Get-Location) 'data/appdata').Replace('\', '/')
Set-Location stacks/management
docker compose config --quiet
docker compose up -d --wait
```

Open [localhost:5001](http://localhost:5001) and create the administrator account. Dockge can read the checkout through a Windows bind mount, but paths resolved inside Dockge can differ from paths Docker Desktop accepts for sibling containers. Use PowerShell Compose for local stack lifecycle commands, especially for stacks with bind mounts. Upstream lists Windows as unsupported. [Dockge installation and platform support](https://github.com/louislam/dockge/tree/1.5.0#readme)

## Debian 13

The defaults assume an amd64 Docker host with the repository at `/opt/homelab` and Dockge data at `/srv/homelab/appdata/management/dockge`. For persistent overrides, copy `.env.example` to `.env` before startup. Keep the stacks source and container paths identical so Docker can resolve bind paths.

From `/opt/homelab/stacks/management`, run `docker compose config --quiet` and `docker compose up -d --wait`. Access the loopback-only UI through an SSH local port forward to server port 5001. Dockge's Docker socket grants administrative control of the host.

Maintain Compose files in Git. Dockge mounts the checkout's stacks directory read-only. After adding a stack through Git, use **Scan Stacks Folder** and operate it from Dockge on Debian. Use Compose to maintain the management stack itself. Keep local secrets in ignored files and back up persistent data separately.
