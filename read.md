Haan Raj, README file me ye simple aur professional mention kar do:

# NFT Website Frontend Deployment

This is a static frontend NFT marketplace website built using HTML, CSS, JavaScript, Bootstrap, and assets.

## Project Files

The project contains:

- `index.html` - Home page
- `explore.html` - Explore page
- `details.html` - NFT details page
- `author.html` - Author page
- `create.html` - Create NFT page
- `assets/` - CSS, JS, and images
- `vendor/` - Bootstrap and external libraries
- `Dockerfile` - Used to containerize the frontend application

## Docker Setup

This project is deployed using Docker with Nginx.

### Dockerfile

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80
Build Docker Image
docker build -t nft-frontend .
Run Docker Container
docker run -d -p 85:80 --name nft-frontend nft-frontend
Check Running Container
docker ps
Test Locally on EC2
curl http://localhost:85
Access Website in Browser
http://13.127.116.202:85
Important Note

If the website does not open in the browser, make sure port 85 is allowed in the AWS EC2 Security Group inbound rules.

Required inbound rule:

Type: Custom TCP
Port: 85
Source: 0.0.0.0/0
Deployment Summary

The frontend project was cloned on an AWS EC2 instance, containerized using Docker, served through Nginx, and exposed using port mapping 85:80.


README create karne ke liye command:

```bash
nano README.md

Paste karo, then save:

CTRL + O
Enter
CTRL + X

Then GitHub push:

git add README.md
git commit -m "Add frontend Docker deployment README"
git push
