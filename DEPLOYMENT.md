# Deployment Guide - Mumanan

## 🌐 Deployment Options

### Option 1: Heroku (Easiest)

1. **Install Heroku CLI**
```bash
npm install -g heroku
heroku login
```

2. **Create Heroku App**
```bash
heroku create mumanan-app
```

3. **Set Environment Variables**
```bash
heroku config:set PORT=5000
heroku config:set CORS_ORIGIN=https://mumanan-app.herokuapp.com
```

4. **Deploy**
```bash
git push heroku main
```

### Option 2: AWS EC2

1. **Launch EC2 Instance**
   - Use Ubuntu 20.04 LTS
   - Configure security groups (ports 80, 443, 5000)

2. **Install Dependencies**
```bash
sudo apt-get update
sudo apt-get install nodejs npm
```

3. **Clone Repository**
```bash
git clone https://github.com/kchaiphairoj-png/mumanan.git
cd mumanan
```

4. **Install and Build**
```bash
npm install
cd client && npm install && npm run build && cd ..
```

5. **Run with PM2**
```bash
sudo npm install -g pm2
pm2 start server.js --name "mumanan"
pm2 startup
pm2 save
```

### Option 3: DigitalOcean App Platform

1. **Connect GitHub Repository**
   - Link your GitHub account to DigitalOcean

2. **Create App**
   - Select `mumanan` repository
   - Choose Node.js buildpack

3. **Configure Environment**
   - Set PORT=5000
   - Set CORS_ORIGIN to your domain

4. **Deploy**
   - Click Deploy

### Option 4: Docker

1. **Create Dockerfile**
```dockerfile
FROM node:16-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

WORKDIR client
RUN npm install && npm run build
WORKDIR ..

EXPOSE 5000

CMD ["npm", "start"]
```

2. **Build and Run**
```bash
docker build -t mumanan .
docker run -p 5000:5000 -e CORS_ORIGIN=http://localhost:3000 mumanan
```

## 📊 Production Configuration

### Environment Variables
```env
PORT=5000
NODE_ENV=production
UPLOAD_DIR=/var/uploads
MAX_FILE_SIZE=52428800
CORS_ORIGIN=https://yourdomain.com
```

### Reverse Proxy (Nginx)
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### SSL Certificate (Let's Encrypt)
```bash
sudo certbot certonly --standalone -d yourdomain.com
```

## 💾 Cloud Storage Integration

### AWS S3 Setup

1. **Install AWS SDK**
```bash
npm install aws-sdk
```

2. **Update server.js**
```javascript
const AWS = require('aws-sdk');
const s3 = new AWS.S3({
  accessKeyId: process.env.AWS_ACCESS_KEY_ID,
  secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  region: process.env.AWS_REGION
});

// Update upload storage to use S3
```

3. **Environment Variables**
```env
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_S3_BUCKET=mumanan-bucket
AWS_REGION=us-east-1
```

## 🔄 Monitoring & Maintenance

### Application Monitoring
```bash
# Check uptime
pm2 list

# View logs
pm2 logs mumanan

# Monitor CPU/Memory
pm2 monit
```

### Database Backups
```bash
# Backup uploads directory
tar -czf uploads-backup.tar.gz uploads/
```

### Log Rotation
```bash
# Using logrotate
sudo cat > /etc/logrotate.d/mumanan << EOF
/var/log/mumanan/*.log {
    daily
    rotate 7
    compress
    delaycompress
}
EOF
```

## 🚀 CI/CD Pipeline

### GitHub Actions
```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '16'
      - run: npm install
      - run: cd client && npm install && npm run build
      - name: Deploy to Server
        run: |
          # Your deployment script
```

## 📈 Scaling Considerations

### Load Balancing
- Use Nginx or AWS ALB for multiple instances
- Implement session management for distributed systems

### Database Replication
- Set up MongoDB/PostgreSQL replication
- Use read replicas for scaling read operations

### Caching Strategy
- Implement Redis for file metadata caching
- Use CDN for static files

## 🔐 Security Checklist

- [ ] Environment variables secured
- [ ] SSL/TLS certificate installed
- [ ] CORS properly configured
- [ ] File validation enforced
- [ ] Rate limiting implemented
- [ ] Input sanitization active
- [ ] Logs monitored
- [ ] Regular backups scheduled
- [ ] Firewall rules configured
- [ ] Dependencies updated

## 📞 Troubleshooting Deployment

| Issue | Solution |
|-------|----------|
| Out of memory | Increase instance size or implement pagination |
| Slow uploads | Check network bandwidth and increase timeout |
| CORS errors | Verify CORS_ORIGIN matches domain |
| File upload limits | Check server limits and reverse proxy settings |
| Permission denied | Fix directory ownership and permissions |

---

**Deployment Guide Complete** ✅
