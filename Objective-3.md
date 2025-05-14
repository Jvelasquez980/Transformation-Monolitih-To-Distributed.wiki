
# Reengineering

- As planned, we divided the monolithic application into three different microservices.

- The first one is the auth-service, which handles user login and registration. It also validates sessions after a successful login.

- The second microservice is the book-service, responsible for all interactions related to books.

- The third is the orders-service, which manages the entire book purchasing process, including every step involved in placing an order.

- Each of these microservices uses its own dedicated database.

- The API Gateway acts as the central communication layer, enabling interaction between all services and routing requests to the appropriate microservice.

## Insfrastructure of the EC2 For each instance and microservice

- Cloud Provider: AWS
- Instances (1): EC2
- - AMI: Ubuntu Server 22.04 LTS
- - Type: t2.micro
- - Available ports: 22 (SSH), 80 (HTTP), 443 (HTTPS)
- Domain: Not available (GoDaddy) It was a subdomain
- Technologies: 
- - Docker
- - Docker Compose
- - Flask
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
Because the database of each service is in sqlite we didnt change anything of the original code.
### 4. Domain Configuration
- We made a subdomain from the domain that we had form goDaddy

### 5. NGINX Configuration
```bash
sudo nano /etc/nginx/sites-available/bookstore
```
```nginx
server {
    server_name www.proyecto2telematica.online;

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
    server_name www.proyecto2telematica.online;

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
sudo certbot --nginx -d www.proyecto2telematica.online
```

## Architecture
![image](https://github.com/user-attachments/assets/af4ed2ed-ff9f-4942-9134-cd31f6a7949a)

