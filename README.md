# FreeLLMAPI Deployment Guide

Run the official pinned image (`ghcr.io/tashfeenahmed/freellmapi:v0.16.70`) across multiple platforms: **Render**, **Railway**, or **Locally on Termux**.

---

## 1. Deploying on Render

Run the official pinned image on a manually created Render Free **Existing Image** Web Service. Render Free has no persistent disk or Shell access and spins down after inactivity. SQLite state survives only when the image uploads an encrypted backup to a private Hugging Face repository and restores it on startup. A healthy HTTP response alone does not demonstrate persistence. `render.yaml` is an optional Blueprint reference, not the deployment path for the existing service; it does not create the required Secret File or Hugging Face repository.

### Prepare
1. Create a **private Hugging Face model repository** with a `main` branch and a fine-grained token authorized to read and write that repository. The backup URL must have the form `https://huggingface.co/<HF_USERNAME>/<PRIVATE_REPO>/resolve/main/freellmapi.db.backup`. Do not use a read-only or expiring download URL. Keep both the private repository and token protected; the backup is encrypted, not public data.
2. In Render, create or edit a Free Web Service using **Existing Image** `ghcr.io/tashfeenahmed/freellmapi:v0.16.70`. Do not select a Git/Dockerfile build, add a disk, or set `PORT` manually.
3. Under Environment > Secret Files, create a file with the **filename** `freellmapi.config.json`. Use `freellmapi.config.json.template` as the shape for valid JSON with your actual admin, provider keys, and optional routing. Render mounts it at `/etc/secrets/freellmapi.config.json`; there is no custom mount-path setting. Never commit or share a populated config, credentials, or tokens.
4. Under Environment > Environment Variables, set `NODE_ENV=production`, `HOST=0.0.0.0`, `FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS=true`, `TRUST_PROXY=1`, `FREEAPI_CONFIG_PATH=/etc/secrets/freellmapi.config.json`, `FREEAPI_DB_BACKUP_URL` to your private repository URL above, and `FREEAPI_DB_BACKUP_INTERVAL_MS=300000`. Set `FREEAPI_DB_BACKUP_TOKEN` to the repository's read/write token and `ENCRYPTION_KEY` to your **existing** 64-character hex key. Generate a new key only for a genuinely new installation (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`). Keep the key unchanged for restores; the backup uses it unless `FREEAPI_DB_BACKUP_KEY` was explicitly configured. Store it securely outside Git. The `.env.example` is a reference, not a file to deploy with filled-in secrets. Save and deploy.

### Verify Backup And Restore
1. Inspect Render logs for successful config application and `[db-backup] uploaded ... to ...`. An initial backup GET 404 is normal before the first upload. Do not redeploy merely because `/api/ping` responds or logs say `Database initialized`; neither proves the backup succeeded.
2. Once upload is confirmed, check `https://<service>.onrender.com/api/ping`, log in, inspect provider keys, and save the unified API key in a password manager. Change the admin password in the dashboard and wait for the **next confirmed upload** before testing persistence.
3. Redeploy from the Render service dashboard (or let the Free service spin down and wake it). Check logs for `[db-backup] restored ... from ...` **before** `Database initialized`. Verify the changed admin password, provider keys, and the **same** unified key using `curl -H "Authorization: Bearer <UNIFIED_KEY>" https://<service>.onrender.com/v1/models`. OpenAI-compatible clients use `https://<service>.onrender.com/v1`; Anthropic-compatible clients use `https://<service>.onrender.com/v1/messages`.

---

## 2. Deploying on Railway

Railway supports deploying Docker images directly with environment variables and persistent storage volumes.

### Prepare
1. Create a new project in Railway and select **Deploy Image** (or deploy from Docker Image registry).
2. Use image URL: `ghcr.io/tashfeenahmed/freellmapi:v0.16.70`.
3. **Persistent Volume (Recommended):** Railway allows mounting a volume. Mount a volume to `/app/data` (or the container's SQLite storage path if configured, or rely on the Hugging Face SQLite backup mechanism).
4. **Configuration (Environment Variables or Config File):**
   - You can supply the configuration directly via inline JSON using the environment variable `FREEAPI_CONFIG_JSON` (copy the contents of `freellmapi.config.json.template` filled with your keys).
   - Alternatively, mount your config file or set variables:
     - `NODE_ENV=production`
     - `HOST=0.0.0.0`
     - `FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS=true`
     - `ENCRYPTION_KEY=<your_64_hex_key>`
     - `FREEAPI_CONFIG_JSON={"admin": {"email": "...", "password": "..."}, "keys": [...]}`
5. Generate a public domain in Railway settings for your service.

---

## 3. Deploying Locally on Termux (Android)

You can run FreeLLMAPI locally on your Android device using Termux via Docker (if rooted/proot-distro with Docker support) or directly via Node.js if running a Node environment. Since the official image is distributed as a Docker container (`ghcr.io/tashfeenahmed/freellmapi:v0.16.70`), here is how to run it in Termux:

### Option A: Using Docker in Termux (Recommended via PRoot Distro)
1. Ensure Termux packages are updated and your Linux distribution (e.g. Ubuntu via `proot-distro`) is installed and running Docker:
   ```bash
   pkg update && pkg install proot-distro
   proot-distro login ubuntu
   ```
2. Run your container with your local config mounted:
   ```bash
   docker run -d \
     --name freellmapi \
     -p 3000:3000 \
     -e HOST=0.0.0.0 \
     -e NODE_ENV=production \
     -e FREEAPI_BLOCK_PRIVATE_PROVIDER_URLS=true \
     -v $HOME/freellmapi.config.json:/etc/secrets/freellmapi.config.json \
     -e FREEAPI_CONFIG_PATH=/etc/secrets/freellmapi.config.json \
     ghcr.io/tashfeenahmed/freellmapi:v0.16.70
   ```
3. Access your local instance at `http://localhost:3000`.

### Option B: Running via Node.js in Termux (Source Code)
If you have cloned the repository source code locally in Termux and have Node.js (v18+) installed:
1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy and configure your config template:
   ```bash
   cp freellmapi.config.json.template freellmapi.config.json
   # Edit freellmapi.config.json with your admin credentials and provider keys
   ```
3. Set environment variables and start the server:
   ```bash
   export HOST=0.0.0.0
   export PORT=3000
   export ENCRYPTION_KEY="<your_64_character_hex_key>"
   npm run start
   ```
4. Access locally at `http://localhost:3000`.

---

## Troubleshooting And Limits

- **Config errors (`ENOENT` / `EACCES`):** If the config path fails with `ENOENT`, verify the Secret File filename and path. If it fails with `EACCES`, remove `FREEAPI_CONFIG_PATH` and set `FREEAPI_CONFIG_JSON` to the **entire JSON document** as an environment variable. Inline JSON takes precedence over the path.
- **Config Validation:** Check the image's v0.16.70 schema and `[config]` warnings; unknown fields or invalid JSON can stop startup.
- **Backups & Persistence:** Free instances on Render/Railway can spin down. Backups are periodic snapshots—changes since the last confirmed upload can be lost on sleep, restart, or redeploy. On Termux local runs, SQLite data is stored locally in the container or app data directory.
