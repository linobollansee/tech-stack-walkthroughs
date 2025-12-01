# Cloud & Hosting Walkthrough

## Heroku
### Deploy a Node.js App
**Prerequisites:** Heroku CLI installed, Git initialized

**Setup:**
```bash
# Login to Heroku
heroku login

# Create app
heroku create my-app-name

# Deploy
git push heroku main

# Open app
heroku open

# View logs
heroku logs --tail

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set API_KEY=your-api-key

# Scale dynos
heroku ps:scale web=1
```

**Procfile:**
```
web: node server.js
```

**package.json (add):**
```json
{
  "scripts": {
    "start": "node server.js"
  },
  "engines": {
    "node": "18.x"
  }
}
```

### Use Cases
- Quick deployment, managed infrastructure
- Addons for databases, monitoring, etc.
- Ideal for prototypes and small-to-medium apps

---

## Render
### Deploy a Web Service
**Setup via Dashboard:**
1. Connect GitHub/GitLab repository
2. Select repository and branch
3. Configure build settings
4. Deploy

**render.yaml (Infrastructure as Code):**
```yaml
services:
  - type: web
    name: my-web-app
    env: node
    buildCommand: npm install
    startCommand: npm start
    envVars:
      - key: NODE_ENV
        value: production
      - key: DATABASE_URL
        fromDatabase:
          name: mydb
          property: connectionString

databases:
  - name: mydb
    databaseName: myapp
    user: myapp_user
```

**Deploy via CLI:**
```bash
# Install Render CLI
npm install -g render-cli

# Deploy
render deploy
```

### Use Cases
- Modern alternative to Heroku
- Free tier with automatic SSL
- Static sites, web services, databases, cron jobs

---

## Cloudflare
### Setup for Website
**Basic DNS Setup:**
1. Add site to Cloudflare
2. Update nameservers at domain registrar
3. Configure DNS records

**Common DNS Records:**
```
Type: A
Name: @
Content: 192.0.2.1
Proxy: On (orange cloud)

Type: CNAME
Name: www
Content: example.com
Proxy: On
```

**Page Rules:**
```
URL: *example.com/*
Settings:
- Cache Level: Cache Everything
- Edge Cache TTL: 1 month
- Browser Cache TTL: 4 hours
```

### Workers (Edge Computing)
```javascript
// worker.js
addEventListener('fetch', event => {
    event.respondWith(handleRequest(event.request))
})

async function handleRequest(request) {
    const url = new URL(request.url)
    
    // Redirect example
    if (url.pathname === '/old-page') {
        return Response.redirect('https://example.com/new-page', 301)
    }
    
    // API response
    if (url.pathname === '/api/hello') {
        return new Response(
            JSON.stringify({ message: 'Hello from Cloudflare Workers!' }),
            { headers: { 'Content-Type': 'application/json' } }
        )
    }
    
    // Fetch and modify
    const response = await fetch(request)
    return response
}
```

### Use Cases
- CDN, DDoS protection, WAF
- DNS management, SSL certificates
- Edge computing with Workers
- Performance optimization

---

## DigitalOcean
### Create a Droplet (VPS)
**Via CLI:**
```bash
# Install doctl
# Download from: https://github.com/digitalocean/doctl

# Authenticate
doctl auth init

# Create droplet
doctl compute droplet create my-droplet \
    --region nyc3 \
    --size s-1vcpu-1gb \
    --image ubuntu-22-04-x64 \
    --ssh-keys your-ssh-key-id

# List droplets
doctl compute droplet list

# SSH into droplet
ssh root@your-droplet-ip
```

### Deploy Node.js App on Droplet
```bash
# On droplet:
# Update system
apt update && apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | bash -
apt install -y nodejs

# Install PM2
npm install -g pm2

# Clone your app
git clone https://github.com/yourusername/your-app.git
cd your-app
npm install

# Start app with PM2
pm2 start server.js --name my-app
pm2 startup
pm2 save

# Setup Nginx reverse proxy
apt install -y nginx

# Configure Nginx
cat > /etc/nginx/sites-available/my-app << 'EOF'
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
EOF

ln -s /etc/nginx/sites-available/my-app /etc/nginx/sites-enabled/
nginx -t
systemctl restart nginx
```

### App Platform (PaaS)
```yaml
# .do/app.yaml
name: my-app
services:
  - name: web
    github:
      repo: yourusername/your-app
      branch: main
    build_command: npm install
    run_command: npm start
    environment_slug: node-js
    envs:
      - key: NODE_ENV
        value: production
    http_port: 3000
databases:
  - name: db
    engine: PG
    version: "14"
```

### Use Cases
- Virtual private servers (Droplets)
- Managed Kubernetes, databases
- Object storage (Spaces)
- App Platform for easy deployment
