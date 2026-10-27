Versions are controlled with **GitHub Releases**. Publishing a release starts `.github/workflows/release.yml`:

1. **Build and test**: restore, build and run all unit tests. If anything fails, nothing is published.
2. **Docker images**: built from `StockFlow.API/Dockerfile` and `StockFlow.ManagementApp/Dockerfile` and pushed to the GitHub Container Registry:
   - `ghcr.io/<owner>/stockflow-api`
   - `ghcr.io/<owner>/stockflow-web` (the management app as static files in a small nginx container)

   Tags: the version (`1.2.0`), the minor line (`1.2`) and `latest` (not for pre-releases).
3. **Cash register**: published on a Windows runner as a self-contained single-file `.exe` (no .NET install needed), zipped and attached to the same release as `StockFlow.CashRegister-v1.2.0-win-x64.zip`.

## Making a release

1. Merge everything into `master`.
2. On GitHub: **Releases → Draft a new release → Choose a tag**, type a new tag like `v1.2.0` (always `v` + major.minor.patch), target `master`, write the notes and click **Publish release**.
3. Follow the progress under **Actions**. When it is done, the images are under **Packages** and the zip is on the release page.

Mark a release as **pre-release** to test it: it gets its version tags but does not move `latest`.

## Versions

- The version comes from the release tag: the workflow builds with `-p:Version=1.2.0` for `v1.2.0`. Local builds use `0.0.0-dev` from `Directory.Build.props` and show as *dev build*.
- `AppVersion` (`StockFlow.Shared/Common/AppVersion.cs`) reads the version from the assembly and compares versions.
- **Management app:** the sidebar shows `StockFlow v1.2.0` (links to the releases page); the releases page shows the management app version and the newest cash register version. The API version is only available through `GET Releases/Version` (for checks, not shown to employees).
- **Cash register:** the window title, the login screen and the status bar show the version. On the login screen it asks the API for the latest release (`Releases/Latest`) and shows *Nieuwe versie … beschikbaar* when a newer version exists.
- The releases page and the update check read GitHub through the API (`GitHubReleaseService`), cached for `Releases:CacheMinutes`, so browsers and registers never call GitHub directly.

## Where it runs

Everything runs on the existing jochemkok.nl server, next to the other sites, behind the nginx + Certbot setup that already serves the domain:

| URL | Container | Local port |
|---|---|---|
| `https://jochemkok.nl/stockflow/api/` | `api` (image `stockflow-api`) | `127.0.0.1:5080` |
| `https://jochemkok.nl/stockflow/management/` | `management` (image `stockflow-web`) | `127.0.0.1:5081` |
| `https://jochemkok.nl/stockflow/public/` | public customer site (later) | `127.0.0.1:5082` |

The containers only listen on `127.0.0.1`, so they are reachable through nginx only. nginx strips the `/stockflow/...` prefix before passing a request on, so the API itself still serves `/Product/GetAll` and so on. The management app image is built with `<base href="/stockflow/management/">` and `ApiBaseUrl` `/stockflow/api/` and `PublicSiteUrl` `/stockflow/public/` (build arguments `BASE_PATH`, `API_BASE_URL` and `PUBLIC_SITE_URL` in `StockFlow.ManagementApp/Dockerfile`). Inside the app all links are relative, so it works under any base path.

## One-time GitHub setup

- **Settings → Actions → General → Workflow permissions**: *Read and write permissions* (the workflow pushes images and uploads the zip with `GITHUB_TOKEN`).
- **Settings → Secrets and variables → Actions → Variables**: add `REGISTER_API_URL` = `https://jochemkok.nl/stockflow/api/`, so the downloaded cash register talks to the server straight away.
- After the first release the packages are private. Either make them public (**Packages → stockflow-api / stockflow-web → Package settings → Change visibility**) or log in on the server (see below).

## One-time server setup

On the server (over SSH):

1. **Install Docker** (if it isn't there yet):
   ```bash
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker $USER     # log out and back in afterwards
   ```
2. **Get the deploy files** into `/opt/stockflow`:
   ```bash
   sudo mkdir -p /opt/stockflow && sudo chown $USER /opt/stockflow && cd /opt/stockflow
   curl -fsSLO https://raw.githubusercontent.com/jochemKok132/StockFlow/master/deploy/docker-compose.yml
   curl -fsSLO https://raw.githubusercontent.com/jochemKok132/StockFlow/master/deploy/nginx-stockflow.conf
   curl -fsSL  https://raw.githubusercontent.com/jochemKok132/StockFlow/master/deploy/.env.example -o .env
   ```
   (If the repository is private, copy the files with `scp` from your computer instead.)
3. **Fill in `.env`**: `nano .env`. `DOMAIN=jochemkok.nl`, `GHCR_OWNER=jochemkok132`, and a new `JWT_KEY` from `openssl rand -base64 64`. `GITHUB_RELEASES_TOKEN` stays empty unless the repository is private.
4. **Log in to GitHub's registry** (only needed while the packages are private), with a personal access token that has `read:packages`:
   ```bash
   echo <token> | docker login ghcr.io -u jochemKok132 --password-stdin
   ```
5. **Start the containers**:
   ```bash
   docker compose up -d
   docker compose ps          # api and management should be "running"
   curl -I http://127.0.0.1:5081/
   ```
6. **Hook it into nginx**: copy the snippet and include it in the existing `server` block for jochemkok.nl, the one with `listen 443 ssl` that Certbot manages, next to the `/vue` location:
   ```bash
   sudo cp nginx-stockflow.conf /etc/nginx/snippets/stockflow.conf
   sudo nano /etc/nginx/sites-available/jochemkok.nl     # add: include /etc/nginx/snippets/stockflow.conf;
   sudo nginx -t && sudo systemctl reload nginx
   ```
   No new certificate is needed, because everything lives under the existing domain.
7. Open `https://jochemkok.nl/stockflow/management/` and log in with a seeded employee. **Change the seeded passwords**: the seed data uses the shared dev password from this wiki.

The SQLite database lives in the Docker volume `stockflow_stockflow-data`, so it survives updates. The API migrates and seeds it on startup.

## Updating the server

**Automatic (recommended):** let the release workflow deploy for you. Add these in **Settings → Secrets and variables → Actions**:

| Kind | Name | Value |
|---|---|---|
| Variable | `DEPLOY_ENABLED` | `true` |
| Secret | `DEPLOY_HOST` | the server's host name or IP |
| Secret | `DEPLOY_USER` | the SSH user (must be in the `docker` group) |
| Secret | `DEPLOY_SSH_KEY` | a private key whose public key is in that user's `~/.ssh/authorized_keys` (make a separate key just for this) |
| Secret | `DEPLOY_PORT` | optional, if SSH isn't on port 22 |

After the images are pushed, the `Deploy to server` job connects over SSH and runs `docker compose pull && docker compose up -d` in `/opt/stockflow`. Pre-releases are never deployed automatically.

**Manual:**

```bash
cd /opt/stockflow && docker compose pull && docker compose up -d
```

With `STOCKFLOW_VERSION=latest` this picks up the newest release. Pin a version (`STOCKFLOW_VERSION=1.2.0`) to stay on it, or set it back to an older one to roll back. A rollback across a database migration may need a backup, so back up the volume before big updates:

```bash
docker run --rm -v stockflow_stockflow-data:/data -v "$PWD":/backup alpine tar czf /backup/stockflow-data.tgz -C /data .
```

## Cash register on the shop computers

1. Download the zip from the **Releases** page in the management app (or the GitHub release page).
2. Unzip it anywhere, for example `C:\StockFlow\CashRegister`.
3. If `REGISTER_API_URL` was not set, open `appsettings.json` and set `ApiBaseUrl` to `https://jochemkok.nl/stockflow/api/`.
4. Start `StockFlow.CashRegister.exe`. To update, download the new zip and replace the files (keep your `appsettings.json`). The login screen tells you when a newer version is available.
