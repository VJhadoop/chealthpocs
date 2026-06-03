# Mendy — Digital Ocean Deployment

## Repo structure

```
your-repo/
├── .do/
│   └── app.yaml                  ← DO App Platform spec
├── Dockerfile
├── nginx.conf
├── .dockerignore
└── mendy-marketing-site.html
```

## Deploy via Digital Ocean App Platform

1. Push this entire folder to a GitHub repo
2. Go to https://cloud.digitalocean.com/apps → **Create App**
3. Connect your GitHub repo and select the branch
4. DO auto-detects the Dockerfile — confirm **HTTP port: 8080**
5. Plan: **Basic XXS ($5/mo)** is enough
6. Click **Deploy**

The `.do/app.yaml` file pre-configures the service so DO won't prompt
for an output directory — it reads the spec and uses the Dockerfile directly.

## Build & test locally

```bash
docker build -t mendy-site .
docker run -p 8080:80 mendy-site
# Open http://localhost:8080
```

## Update the site

Push a new commit — DO App Platform redeploys automatically.
