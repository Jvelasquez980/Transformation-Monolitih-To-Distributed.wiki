# Deployment of the monolitith app

- The first objective was to deploy the BookStore monolithic application (developed in Flask + MySQL and contained with Docker) on an EC2 instance on AWS. A dedicated domain was set up, an SSL certificate was integrated using Let's Encrypt, and NGINX was used as a reverse proxy.

## Insfrastructure

- Cloud Provider: AWS
- Instances (1): EC2
- - AMI: Ubuntu Server 22.04 LTS
- - Type: t2.micro
- - Available ports: 22 (SSH), 80 (HTTP), 443 (HTTPS)
- Domain: proyecto2telematica.online (GoDaddy)
- Technologies: 
- - Docker
- - Docker Compose
- - Flask
- - SQLite
- - NGINX
- - Certbot (SSL)

## Steps mades
### 1. Creation of the VM
- - An instance was created on EC2 with Ubuntu Server
- - The security rules have been set up to enable the http/https traffic
- - The key pairs have been create
### 2. Dependencies Installation
```bash
sudo apt update
sudo apt install -y docker.io docker-compose nginx certbot python3-certbot-nginx
sudo systemctl enable docker
sudo usermod -aG docker $USER
```
### 3. Deployment
```bash
git clone https://github.com/<usuario>/bookstore-monolitica.git
cd Transformation-Monolitih-To-Distributed
docker-compose up -d
```
### 4. Domain Configuration
- We adquired the domain from GoDaddy
- We maded a register "A" pointing the public IP of the EC2 instance

### 5. NGINX Configuration
```bash
sudo nano /etc/nginx/sites-available/bookstore
```
```nginx
server {
    server_name proyecto2telematica.online;

    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/proyecto2telematica.online/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/proyecto2telematica.online/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot


}
server {
    listen 80;
    server_name proyecto2telematica.online;

    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

```
- Activation
```bash
sudo ln -s /etc/nginx/sites-available/bookstore /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```
### 6. Certification SSL with 
```bash
sudo certbot --nginx -d proyecto2telematica.online
```

## Final Result 
- https://proyecto2telematica.online


## 7. Architecture

![arquitecturaobj1](https://github.com/user-attachments/assets/d1cbebc7-20d0-48aa-be27-9983d8877e66)


