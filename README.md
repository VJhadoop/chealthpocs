# Mendy — Docker Deployment

Static marketing site served via nginx:alpine.

## Files

```
Dockerfile
nginx.conf
.dockerignore
mendy-marketing-site.html   ← your site (place in same folder)
```

## Build & run locally

```bash
docker build -t mendy-site .
docker run -p 8080:80 mendy-site
# Open http://localhost:8080
```

---

## Deploy to Digital Ocean App Platform (easiest)

1. Push these files (plus `mendy-marketing-site.html`) to a GitHub repo
2. Go to https://cloud.digitalocean.com/apps → **Create App**
3. Connect your GitHub repo
4. Digital Ocean auto-detects the Dockerfile — click **Next**
5. Plan: **Basic** ($5/mo) is plenty for a static site
6. Set **HTTP port** to `80`
7. Click **Deploy**

Your site gets a `*.ondigitalocean.app` URL instantly.
Add a custom domain in App Settings → Domains.

---

## Deploy to Digital Ocean Droplet (manual)

```bash
# 1. SSH into your droplet
ssh root@YOUR_DROPLET_IP

# 2. Install Docker
curl -fsSL https://get.docker.com | sh

# 3. Copy files to droplet (run locally)
scp Dockerfile nginx.conf .dockerignore mendy-marketing-site.html root@YOUR_DROPLET_IP:/opt/mendy/

# 4. On the droplet — build and run
cd /opt/mendy
docker build -t mendy-site .
docker run -d --restart always -p 80:80 --name mendy mendy-site
```

### Update the site

```bash
# Rebuild with new HTML, zero-downtime swap
docker build -t mendy-site .
docker stop mendy && docker rm mendy
docker run -d --restart always -p 80:80 --name mendy mendy-site
```

---

## Health check

Digital Ocean App Platform pings `/health` — it returns `200 ok`.
You can also use this for uptime monitors.

## Port

The container listens on **port 80**. Digital Ocean App Platform handles
TLS/HTTPS termination automatically in front of the container.
