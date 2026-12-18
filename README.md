# AWS 3-Tier Architecture — Feedback Web Application (GUVI Project-01)

Deploy a scalable, secure Python feedback application on *Amazon Web Services* using a classic *three-tier architecture*: web (Nginx), application (Flask), and database (Amazon RDS MySQL), with dual Application Load Balancers and tier-isolated security groups.

*Author:* YOUR_NAME  
*Region:* ap-southeast-2 (Asia Pacific — Sydney)  
*Course / project:* GUVI — Project-01: Building Scalable, Secure, and High-Performance Web Applications with AWS 3-Tier Architecture

---

## Live demo

| Item | Link |
|------|------|
| *Public Application Load Balancer* | http://3tire-alb-public-1449366547.ap-southeast-2.elb.amazonaws.com |

> *Note:* AWS resources may be stopped or deleted after submission to control cost. If the link is unavailable, refer to the PDF report and screenshots in this repository.

---

## Architecture overview

Internet │ ▼ [ Internet-facing ALB ] ── HTTP :80 │ ▼ [ Web tier — EC2 + Nginx ] (public subnets) │ /api/* reverse proxy ▼ [ Internal ALB ] ── HTTP :80 → targets :5000 │ ▼ [ App tier — EC2 + Flask ] (private app subnets) │ ▼ [ RDS MySQL — feedbackdb ] (private DB subnets)

*Supporting network:* VPC 10.0.0.0/16, 6 subnets (2 AZs), Internet Gateway, NAT Gateway, separate route tables for public / app / DB tiers.

*Request flow for form submit:* Browser → POST /api/submit → Nginx → Internal ALB → Flask /submit → INSERT into feedbackdb.feedback.

---

## AWS resources (reference naming)

| Layer | Resources |
|-------|-----------|
| *Network* | guviproject1-3tier-vpc, public / private app / private DB subnets |
| *Web* | guviproject1-3tier-web-01, 3tire-sg-web, Nginx |
| *App* | guviproject1-3tire-app-01, guviproject1-3tire-sg-app, Flask :5000 |
| *Database* | guviproject1-3tire-mysql, guviproject1-3tire-sg-db |
| *Load balancing* | 3tire-alb-public, 3tire-alb-internal, 3tire-tg-web, 3tire-tg-app |

---

## Application source

Application files are based on the official course repository:

**https://github.com/Vennilavanguvi/Three-Tier-Architecture**

| File | Purpose |
|------|---------|
| index.html | Feedback form UI |
| app.py | Flask API (/, /submit) |
| nginx.conf | Static site + proxy to internal ALB |
| App.md, DB.md, proxy.md | Setup instructions |

This repo may include local copies or documentation exports for submission; infrastructure is provisioned manually in the AWS Console (unless you add IaC later).

---

## Project tasks completed

- [x] *Task 1* — VPC, subnets, IGW, NAT, route tables  
- [x] *Task 2* — Web tier (Nginx, HTML)  
- [x] *Task 3* — App tier (Flask on private EC2, Session Manager)  
- [x] *Task 4* — RDS MySQL, schema, connectivity  
- [x] *Task 5* — Security groups (ALB, web, app, DB)  
- [x] *Task 6* — Internet-facing Application Load Balancer  
- [x] *Task 7* — Internal Application Load Balancer  
- [x] *Task 8* — Nginx reverse proxy for /api/  
- [x] *Task 9* — Flask ↔️ RDS integration  
- [x] *Task 10* — End-to-end validation  
- [ ] *Bonus* — Auto Scaling (not implemented)

---

## Repository contents

| Path | Description |
|------|-------------|
| README.md | This file |
| docs/ | Project report (PDF/Word), architecture diagram (optional) |
| sql/schema.sql | feedback table DDL (optional) |
| app/ | Reference copies of app.py, nginx.conf, index.html (optional, no secrets) |

---

## Database schema

```sql
CREATE DATABASE feedbackdb;
USE feedbackdb;

CREATE TABLE feedback (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    feedback TEXT,
    created TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
