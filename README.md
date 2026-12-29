## Hi there 👋

# 💫 About Me:
👩🏻‍💻Aspiring DevOps Engineer focused on automation and cloud technologies<br> 👍🏻Hands-on experience with Linux, Git, Docker, and CI/CD tools<br>☁️ Learning cloud platforms and container orchestration<br>📈 Passionate about improving system reliability and deployment efficiency


## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/www.linkedin.com/in/ritika-arya-)  [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:ritikawork2025@gmail.com) 

# 💻 Tech Stack:
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white) ![Bash Script](https://img.shields.io/badge/bash_script-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![Jenkins](https://img.shields.io/badge/jenkins-%232C5263.svg?style=for-the-badge&logo=jenkins&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![Apache Tomcat](https://img.shields.io/badge/apache%20tomcat-%23F8DC75.svg?style=for-the-badge&logo=apache-tomcat&logoColor=black)
## 📂Projects

Welcome! Below are some of the hands-on projects I’ve built while working with DevOps tools, cloud platforms, and automation technologies.

### 🐮 [Wisecow on Kubernetes with CI/CD](https://github.com/Ritika-work2025/wisecow)

A small web app packed with Docker and run on Kubernetes with HTTPS. The original app is by nyrahul; I built the deployment around it.

- **Docker + Kubernetes:** app runs as 2 pods behind a Service
- **HTTPS:** Traefik Ingress with a self-signed TLS certificate
- **CI/CD:** GitHub Actions builds the image, pushes it to GHCR and deploys it to a local cluster through a self-hosted runner
- **Bash scripts:** one checks CPU, memory, disk and processes; the other checks if the app is up or down

Tools: Docker, Kubernetes, Traefik, GitHub Actions, Bash

### [Auto-Scaling Web App on AWS with Terraform](https://github.com/Ritika-work2025/-terraform-aws-autoscaling-webapp)

A highly available web app on AWS, built entirely with Terraform.

- VPC with two public subnets across two availability zones
- Security groups so servers accept traffic only from the load balancer
- Application Load Balancer with health checks
- Auto Scaling Group that keeps 1 to 3 servers running and replaces failed ones

Tools: AWS, Terraform, Git, GitHub

### 🚀 [Automated AWS Deployment with Docker & GitHub Actions](https://github.com/Ritika-work2025/aws-devops-portfolio)

Push code to GitHub and the website updates itself on AWS in about 2 minutes.

- **CI/CD:** GitHub Actions runs tests, builds the Docker image, deploys to EC2 and checks the site is healthy
- **Infrastructure as Code:** Terraform creates the EC2 server, security group, SSH key and Elastic IP
- **Docker + Nginx:** app runs in a non-root container behind an Nginx reverse proxy
- **Cost-aware:** the whole setup is torn down with `terraform destroy` when not in use

Tools: AWS EC2, Terraform, Docker, GitHub Actions, Nginx, Python

### 💰 [AWS Cost Scanner](https://github.com/Ritika-work2025/aws-cost-scanner)

A read-only Python tool that finds forgotten AWS resources that still cost money.

- Scans every enabled AWS region for unattached EBS volumes and unused Elastic IPs
- Shows an estimated monthly cost for each one
- Set to run daily with GitHub Actions
- Only reports; it never stops or deletes anything

Tools: Python, boto3, AWS, GitHub Actions



### ✍️ Random Dev Quote
![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
