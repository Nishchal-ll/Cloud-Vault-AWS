# DevSecOps Engineer Roadmap: 30-Day AWS, Go & Security Guide (Plain-English Edition)

> **Who this is for:** Backend developer learning **Go**, **AWS**, and **DevSecOps** hands-on by building a real project from scratch.
> **Goal:** Learn something new **every single day for 30 days** — get a real production setup running in **7 days**, then add security, Docker, CI/CD, and Terraform over **Days 8–30** so you can land a **DevSecOps Engineer** job.

---

## 1. Plain-English Glossary (Read This First!)

Whenever you see an AWS or security acronym in this guide, here is what it actually means in simple words:

### AWS Terms (in plain English)
| Term | What It Actually Means |
| :--- | :--- |
| **EC2** | A virtual Linux computer you rent in AWS (like a VPS / DigitalOcean droplet). |
| **VPC** | Your own private virtual network inside AWS where your servers and databases live. |
| **Public vs. Private Subnet** | Rooms inside your VPC. **Public subnet** = has a door to the internet. **Private subnet** = hidden from the internet (where your app and database should live). |
| **Security Group (SG)** | A virtual firewall around a server or database that controls which ports (like `80`, `443`, `5432`) are allowed in or out. |
| **IAM (Users & Roles)** | AWS's permission system. A **User** is for a human; a **Role** is a temporary badge you attach to a server (like EC2) so it can talk to S3 or Secrets Manager **without** storing passwords/keys in a file. |
| **RDS** | A managed database service (like PostgreSQL or MySQL) where AWS handles installation, backups, and patching for you. |
| **S3** | Cloud file storage for images, PDFs, backups, etc. (like a giant cloud hard drive with URLs). |
| **Secrets Manager** | A secure vault in AWS that stores your `.env` secrets (DB password, JWT key) instead of putting them in files or code. |
| **KMS** | AWS's encryption key manager — locks/encrypts your files, database, and secrets so nobody can read raw disk data. |
| **ALB (Load Balancer)** | A traffic cop in front of your servers that receives HTTPS requests and forwards them to your app servers. |
| **WAF (Web Firewall)** | A shield in front of your Load Balancer that blocks hackers (SQL injection, bots, spam requests). |
| **ACM** | Free SSL/HTTPS certificates managed automatically by AWS (like Let's Encrypt). |
| **ECR** | A private storage locker for your Docker images inside AWS (like a private Docker Hub). |
| **CloudWatch** | Where your server logs (`error.log`, app logs) and graphs (CPU usage, memory, error counts) go, plus email alerts when something breaks. |
| **CloudTrail** | A security camera for your AWS account — records *who* clicked or changed *what* in AWS and when. |
| **GuardDuty** | AWS's alarm system that watches your account for hacker behavior (like crypto-mining or stolen keys). |
| **SSM (Session Manager)** | Lets you open a terminal inside your EC2 server safely from AWS **without** needing SSH port 22 open to the internet. |

### DevSecOps Terms (in plain English)
| Term | What It Actually Means |
| :--- | :--- |
| **DevSecOps** | DevOps + Security built into every step automatically, instead of checking security at the very end. |
| **CI/CD** | Automated pipeline (e.g., GitHub Actions) that tests, scans, and deploys your code every time you `git push`. |
| **Secret Scanning** (`gitleaks`) | A tool that stops you from accidentally pushing passwords, `.env`, or `.pem` keys to GitHub. |
| **Code Security Scan / SAST** (`gosec`, `Semgrep`) | Scans your own Go source code for security bugs before the app even runs. |
| **Library Scan / SCA** (`govulncheck`) | Checks third-party packages in `go.mod` for known security holes. |
| **Container Scan** (`Trivy`) | Checks your Docker image for outdated or vulnerable Linux packages. |
| **Live App Scan / DAST** (`OWASP ZAP`) | Tests your running API from the outside like a hacker to find weak headers or open holes. |
| **IaC (Terraform)** | Writing your AWS setup (VPC, EC2, RDS, firewalls) as code files instead of clicking buttons in the AWS website. |
| **IaC Scan** (`Checkov`) | Checks your Terraform files *before* creating AWS resources to catch mistakes (like accidentally making a database public). |
| **OIDC** | A safe way for GitHub Actions to log into AWS using a short-lived temporary token instead of saving permanent AWS passwords in GitHub. |
| **SBOM** (`Syft`) | An ingredient list of every library and package inside your Docker image. |

---

## 2. What Was Missing in the Original 8-Week Plan?

The original 8-week plan taught **basic Cloud / DevOps**, which is a good start, but **DevSecOps Engineer jobs** also expect:
1. **Faster pace for a backend developer**: Since you already understand REST APIs, databases, and auth, you don't need 8 weeks. **30 focused days** is enough to learn Go, AWS, and DevSecOps together.
2. **Automatic security checks in GitHub Actions**: Scanning for leaked secrets, bad code, vulnerable libraries, vulnerable Docker images, and misconfigured Terraform before deploying.
3. **Real AWS security tools**: Not just EC2 + IAM, but also **Secrets Manager**, **encryption (KMS)**, **audit logs (CloudTrail)**, and **threat alerts (GuardDuty)**.
4. **Secure coding**: Protecting your Go API against common web attacks (SQL injection, broken auth, users accessing other users' data).

> **Day 0 Security Fix (Already Started):**
> We added a `.gitignore` so your private SSH key (`go-api-key.pem`) and compiled `server` file never get pushed to GitHub. Move `go-api-key.pem` out of this folder right now:
> ```bash
> mv go-api-key.pem ~/.ssh/go-api-key.pem
> chmod 400 ~/.ssh/go-api-key.pem
> ```

---

## 3. How AWS Actually Works in Production

In real companies, you **never** put your app server and database directly on the public internet. Here is how traffic and deployments actually flow:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                     1. HOW USER TRAFFIC REACHES YOUR APP                     │
└──────────────────────────────────────────────────────────────────────────────┘
  [Internet Users]
         │ HTTPS (port 443)
         ▼
  [AWS WAF + HTTPS Certificate]    (Blocks attacks & encrypts traffic)
         │
         ▼
  [Load Balancer (ALB)]            (Public Subnet — the ONLY public entry point)
         │ HTTP (port 8080)
         ▼
  [Your Go API Server (EC2/Docker)] (Private Subnet — hidden from internet)
         ├──► [RDS PostgreSQL]      (Private Subnet — encrypted database)
         ├──► [Amazon S3]           (Private file storage for uploads)
         ├──► [Secrets Manager]     (Fetches DB password & JWT secret safely)
         └──► [CloudWatch]          (Stores app logs & sends error alerts)

┌──────────────────────────────────────────────────────────────────────────────┐
│                2. HOW CODE DEPLOYS SAFELY (DEVSECOPS PIPELINE)               │
└──────────────────────────────────────────────────────────────────────────────┘
  [You write code] ──► [git push to GitHub]
                              │
                              ▼
             ┌──────────────────────────────────────────────┐
             │     GitHub Actions Automatic Security Gate   │
             │  1. Check for leaked passwords (gitleaks)    │
             │  2. Check Go code & packages (gosec/govuln)  │
             │  3. Check Terraform files (Checkov)          │
             │  4. Build small, non-root Docker image       │
             │  5. Scan Docker image for CVEs (Trivy)       │
             └──────────────────────────────────────────────┘
                              │ Temporary AWS login (OIDC — no static keys)
                              ▼
                        [Amazon ECR] ──► Deploys to [EC2 Server]

┌──────────────────────────────────────────────────────────────────────────────┐
│                    3. WATCHING YOUR AWS ACCOUNT 24/7                         │
└──────────────────────────────────────────────────────────────────────────────┘
  [Every AWS action] ──► [CloudTrail (Audit Log)] + [GuardDuty (Threat Alerts)]
```

### 7 Simple Rules of Production AWS
1. **Hide your servers & database:** Only the Load Balancer (or Nginx) faces the internet. Your database should **never** have a public IP.
2. **Never save AWS Access Keys in files or GitHub:** Use **IAM Roles** for EC2 and **OIDC** for GitHub Actions.
3. **Never put passwords in `.env` on GitHub or inside Docker images:** Load them from **AWS Secrets Manager**.
4. **Don't SSH into production to edit code:** Build a tested, scanned Docker image and deploy that image cleanly.
5. **Write your AWS setup as code (Terraform):** So you can rebuild or destroy your entire AWS setup in 2 minutes with zero manual clicking mistakes.
6. **Lock down firewalls tightly:** Only open the exact port needed, only to the exact server that needs it.
7. **Log everything and set alerts:** If your API crashes or someone logs into your AWS account unexpectedly, you should get an email alert immediately.

---

## 4. Essential Theory (Simple Version — 25 Mins/Day)

You only need 5 core theory areas to sound confident in DevSecOps interviews:

1. **Networking Basics**
   - **IP ranges (CIDR):** Like house addresses inside a neighborhood. `10.0.0.0/16` is your whole VPC neighborhood; `10.0.1.0/24` is one street (subnet) inside it.
   - **Public vs. Private Subnet:** A public subnet has a route to an **Internet Gateway** (can talk to the internet). A private subnet does not.
   - **HTTPS / TLS:** Encrypts traffic between browser and server so nobody on Wi-Fi/internet can read passwords or tokens.
2. **Linux Server Security**
   - Never run your Go app as `root`. Create a normal user (`appuser`) with minimal permissions.
   - Use `systemd` so Linux automatically restarts your Go API if it crashes or the server reboots.
   - Turn off SSH password login (only allow SSH keys, or use AWS SSM to close port 22 completely).
3. **AWS Security Model**
   - **Shared Responsibility:** AWS protects the physical data centers and hardware; **you** are responsible for your IAM permissions, firewall rules, OS updates, encryption, and app code.
   - **How IAM Decides Allow vs. Deny:** Everything is **blocked by default**. An explicit **Allow** lets it through. An explicit **Deny** *always* wins over everything else.
   - **Encryption (KMS):** Scrambles data stored in RDS, S3, and disks so even stolen disks are unreadable.
4. **Web & API Security (OWASP Top 10)**
   - **SQL Injection:** Never concatenate user input into SQL strings; always use parameterized queries (`$1, $2`).
   - **Broken Object Access (BOLA / IDOR):** Always check that the logged-in user actually owns the record they are requesting.
   - **Weak Auth:** Hash passwords with `bcrypt`, set short JWT expiry times, and never hardcode JWT secrets.
   - **Rate Limiting & Upload Limits:** Stop attackers from spamming your endpoints or uploading 5GB files to crash your server.
5. **How Automated Security Pipelines Work**
   - **Shift-Left** just means: *"catch security bugs early while writing code or opening a PR, before they ever reach production."*

---

## 5. Go Learning Track (Simple API → Production API → AWS Security Tool)

You will learn Go **step by step** as this project grows — starting from your 19-line `main.go` and leveling up each week:

| Stage | What You Build in Go | Go Concepts You Master |
| :--- | :--- | :--- |
| **Stage 1: Simple API** *(Days 1–3)* | `/api/health` endpoint with timeouts, graceful shutdown & JSON logs | `package main`, `net/http`, `http.Server`, `encoding/json`, `log/slog`, `go test` |
| **Stage 2: Structured REST API** *(Days 8–9)* | Multi-file CRUD API (`/projects`, `/register`, `/login`) | Folders (`cmd/api`, `internal/`), structs & JSON tags, middleware (`func(http.Handler) http.Handler`), error handling (`if err != nil`), `bcrypt` & JWT |
| **Stage 3: Database & Cloud SDK** *(Days 10–12)* | Connect Go to PostgreSQL (RDS), Secrets Manager & S3 | `pgx` / `database/sql` parameterized queries, `context.Context`, `aws-sdk-go-v2`, file upload validation (`http.MaxBytesReader`) |
| **Stage 4: Secure & Testable Go** *(Days 13–15)* | Hardened Go binary inside a minimal Docker image | `httptest` unit/integration tests, static builds (`CGO_ENABLED=0`), `gosec`, `govulncheck` |
| **Stage 5: Go Security Automation CLI** *(Day 27)* | `aws-sec-audit` CLI that scans an AWS account for security issues | CLI flags (`flag`), AWS SDK v2 (`s3`, `ec2`, `iam`), concurrent checks with goroutines, JSON/Markdown report generation |

> **Using AI Coding Agents Smartly:** It's totally fine to use AI to help write Go code — just make sure you **read every line**, understand how errors, timeouts, SQL queries, and auth work, and always verify with `go test`, `gosec`, and `govulncheck`.

---

## 6. Your 30-Day Fast-Track Roadmap (1 New Thing Every Day)

> **Daily Habit (1.5 hrs/day):** 25 min reading/theory + 60 min hands-on AWS/code + 10 min notes & `git commit`.

### Week 1: The 7-Day Production Sprint (Get Live & Secure Fast!)
*Goal: Turn your simple `main.go` into a real, hardened, HTTPS API running on AWS in 7 days.*

| Day | Today's Topic | What You Learn & Build |
| :--- | :--- | :--- |
| **Day 1** | **Clean Repo + Production Go Server** | Move `go-api-key.pem` to `~/.ssh/`. Add server timeouts, JSON logging (`slog`), and a simple `go test` to `main.go`. Push to GitHub. |
| **Day 2** | **Linux Hardening + `systemd`** | Run your Go API as a background `systemd` service under a non-root user (`appuser`) on EC2 so it auto-restarts on crash/reboot. Enable Linux firewall (`ufw`). |
| **Day 3** | **Nginx + HTTPS + Security Headers** | Put Nginx in front of Go (`port 80/443 → 8080`), add basic security headers + rate limiting, and set up HTTPS (Let's Encrypt if you have a domain, or self-signed to practice). |
| **Day 4** | **Build Your Own AWS Network (VPC)** | Understand IP ranges (`10.0.0.0/16`). Create your own VPC with 2 public subnets, 2 private subnets, an Internet Gateway, and route tables. |
| **Day 5** | **IAM Roles (No Static Keys!)** | Learn how AWS permissions work. Create a strict IAM Role for your EC2 server so it can talk to AWS services without saving any passwords on disk. |
| **Day 6** | **Firewalls (Security Groups) + No-SSH Login** | Lock down your EC2 Security Group. Test **AWS SSM Session Manager** so you can access your server terminal without leaving SSH port 22 open to hackers. |
| **Day 7** | **Week 1 Checkpoint** | Review your setup, update `README.md` with your architecture diagram, and check your AWS Billing Dashboard ($0 surprises!). |

---

### Week 2: Real Database, File Uploads, Secrets & Secure Go API (Days 8–14)
*Goal: Upgrade your API with real auth, a private database, private S3 uploads, and local security scanners.*

| Day | Today's Topic | What You Learn & Build |
| :--- | :--- | :--- |
| **Day 8** | **Go CRUD API + PostgreSQL** | Organize your Go code cleanly (`cmd/api`, `internal/handlers`). Add `/projects` CRUD endpoints using safe parameterized SQL queries. |
| **Day 9** | **Secure Login & API Protection** | Add `/register` and `/login` (bcrypt + JWT). Add ownership checks (users can only edit their own projects) and request size limits. |
| **Day 10** | **Private AWS Database (RDS)** | Create a PostgreSQL database in RDS inside your **private subnets** (no public access!), turn on KMS encryption, and allow port `5432` **only** from your EC2 Security Group. |
| **Day 11** | **AWS Secrets Manager** | Move your DB password and JWT secret into AWS Secrets Manager. Update your Go app to read secrets from AWS at startup using its IAM Role. |
| **Day 12** | **Private File Uploads (Amazon S3)** | Create a private, encrypted S3 bucket (block all public access). Add a `/upload` endpoint in Go that validates file type/size and uploads safely to S3. |
| **Day 13** | **Your First Security Scanners** | Run `gitleaks` (secret check), `gosec` (Go code security check), and `govulncheck` (package vulnerability check) locally and fix any warnings. |
| **Day 14** | **Threat Modeling & Tests** | Write `go test` checks for auth/security. Write a simple 1-page `docs/THREAT_MODEL.md` listing "what could go wrong and how we blocked it." |

---

### Week 3: Docker & Automated DevSecOps CI/CD Pipeline (Days 15–21)
*Goal: Package your app safely in Docker and build a GitHub Actions pipeline that scans and deploys automatically.*

| Day | Today's Topic | What You Learn & Build |
| :--- | :--- | :--- |
| **Day 15** | **Small, Hardened Docker Image** | Write a multi-stage `Dockerfile` using a minimal `distroless` base image running as a **non-root** user (tiny image = far fewer security holes). |
| **Day 16** | **Docker Vulnerability Scan (`Trivy`)** | Scan your Docker image with **Trivy** so it fails if `HIGH` or `CRITICAL` vulnerabilities exist. Generate an ingredient list (SBOM) with **Syft**. |
| **Day 17** | **Private Docker Registry (Amazon ECR)** | Create an ECR repository in AWS with encryption and auto-cleanup rules (to keep costs low). Push your Go Docker image to ECR. |
| **Day 18** | **Keyless GitHub → AWS Login (OIDC)** | Connect GitHub Actions to AWS using **OIDC** so GitHub gets a temporary login badge instead of storing permanent AWS keys in GitHub Secrets. |
| **Day 19** | **Full DevSecOps CI Pipeline** | Build `.github/workflows/ci-sec.yml`: on every push, run `gitleaks` → `gosec` → `govulncheck` → `go test` → Docker build → `Trivy` scan → push to ECR. |
| **Day 20** | **Auto-Deploy + Live Security Scan** | Auto-deploy the new ECR image to EC2 from GitHub Actions. Run **OWASP ZAP** against your running API to spot missing headers or weak configs. |
| **Day 21** | **Image Signing + Pipeline Demo** | Sign your Docker image with **Cosign**. Test opening a Pull Request with a fake secret or bad code and screenshot GitHub Actions blocking it (great for LinkedIn!). |

---

### Week 4: Monitoring, Terraform (IaC), Security Tool & Job Launch (Days 22–30)
*Goal: Learn AWS monitoring, automate AWS infrastructure with Terraform, build a Go security CLI, and launch your portfolio.*

| Day | Today's Topic | What You Learn & Build |
| :--- | :--- | :--- |
| **Day 22** | **Logs & Alerts (CloudWatch)** | Send your Go app logs to CloudWatch Logs. Create an alarm that emails you if EC2 CPU goes over 80% or your API returns 500 errors. |
| **Day 23** | **AWS Audit & Threat Detection** | Enable **CloudTrail** to see every API call in your account. Explore **GuardDuty** and **Security Hub** (turn them off after exploring if outside free trial). |
| **Day 24** | **Load Balancer (ALB) + WAF** | Practice putting an Application Load Balancer + HTTPS certificate (ACM) + WAF in front of EC2, then delete the ALB right after so you don't pay hourly fees. |
| **Day 25** | **Terraform Basics (AWS as Code)** | Write Terraform files (`terraform/`) to create your VPC, subnets, Security Groups, IAM role, S3, and EC2 automatically. Store Terraform state safely in S3. |
| **Day 26** | **Terraform Security Scan (`Checkov`)** | Run **Checkov** on your Terraform files to catch insecure AWS settings *before* deploying. Add it to GitHub Actions so every PR is checked automatically. |
| **Day 27** | **Build Portfolio Project #2 (Go Security CLI)** | Build a small Go CLI (`aws-sec-audit`) using AWS SDK for Go that scans an AWS account for public S3 buckets, open `0.0.0.0/0` firewalls, and unencrypted disks, printing a clean report. |
| **Day 28** | **Kubernetes (EKS) Security Overview** | Read & understand how Dockerized apps run in Kubernetes/EKS (Pods, RBAC permissions, NetworkPolicies) so you can answer basic K8s interview questions. |
| **Day 29** | **Incident Response Practice** | Practice what to do if an AWS key leaks or your API goes down. Write a short `docs/RUNBOOK.md` showing your step-by-step response plan. |
| **Day 30** | **Cleanup, Resume & LinkedIn Launch** | Destroy unused AWS resources (`terraform destroy`), polish your GitHub READMEs with diagrams & screenshots, update your CV, and publish your LinkedIn post! |

---

## 7. Three Portfolio Projects to Put on GitHub & LinkedIn

1. **`clouddeploy-secure-aws` (This Repo — Your Main Project)**
   - Hardened Go API + Private RDS + Private S3 + Secrets Manager + Distroless Docker + GitHub Actions DevSecOps Pipeline (`gitleaks`, `gosec`, `Trivy`, `Checkov`, `OWASP ZAP`) + CloudWatch + Terraform.
2. **`aws-sec-audit` (Go Security Automation CLI)**
   - A small Go tool you wrote that automatically scans an AWS account for common security mistakes (public S3 buckets, open SSH/DB ports, missing MFA) and prints a report. *Hiring managers love seeing DevSecOps candidates who can write security tools in Go!*
3. **`terraform-aws-secure-modules` (Reusable Secure AWS Templates)**
   - Clean Terraform templates for a secure VPC, EC2, RDS, and S3 with automatic `Checkov` security checks on every GitHub Pull Request.

---

## 8. Best Certification Path (Simple & High Value)

Certifications help your resume get past HR filters. **Skip AWS Cloud Practitioner** (too basic for a backend dev) and follow this order:

1. **AWS Certified Solutions Architect – Associate (`SAA-C03`)** *(~$150 — take in Month 2)*
   - The #1 most requested AWS cert; proves you understand how AWS networking, servers, databases, and security fit together.
2. **HashiCorp Terraform Associate** *(~$70 — take 2 weeks later)*
   - Affordable, fast, and proves you know Infrastructure as Code.
3. **AWS Certified Security – Specialty (`SCS-C02`)** *(~$300 — take in Month 4–5)*
   - Major career booster specifically for DevSecOps / Cloud Security roles.

---

## 9. AWS Cost Safety Rules (Do This on Day 1!)

- [ ] Set a **$5 and $10 Billing Alert** in AWS Billing & Cost Management immediately.
- [ ] Stick to **Free Tier** sizes (`t2.micro`/`t3.micro` for EC2, `db.t3.micro`/`db.t4g.micro` for RDS).
- [ ] **Always delete** NAT Gateways, Load Balancers (ALB), and practice RDS databases right after testing — they charge by the hour even when idle.
- [ ] Stop your EC2 server when you finish studying for the night.

---

## 10. How to Sell Yourself in Interviews (Backend → DevSecOps)

Your backend background is a **huge advantage**:
> *"Because I come from a backend engineering background and build services and security tools in Go, I don't just run security scanners and hand reports to developers — I understand APIs, databases, and CI/CD well enough to fix vulnerabilities directly and build security checks that don't slow engineers down."*

### Practice Explaining These 6 Things Out Loud
1. How a request travels from a user's browser → HTTPS → Load Balancer → Private App Server → Private Database.
2. Why IAM Roles and GitHub OIDC are much safer than saving AWS access keys.
3. How your GitHub Actions pipeline automatically blocks leaked secrets, vulnerable Go packages, bad Docker images, and insecure Terraform.
4. What you would do in the first 15 minutes if someone accidentally pushed an AWS key to GitHub.
5. How you prevent common API bugs (SQL injection, users accessing another user's data, hardcoded secrets).
6. How CloudWatch (app logs/alerts) and CloudTrail (AWS audit logs) help you investigate an outage or attack.

---

## 11. 30-Day Checklist

- [ ] **Day 0:** Move `go-api-key.pem` to `~/.ssh/` + set $5 AWS Billing Alert
- [ ] **Week 1 (Days 1–7):** Production Go server, `systemd`, Nginx/HTTPS, Custom VPC, IAM Role, SSM
- [ ] **Week 2 (Days 8–14):** Auth + Postgres CRUD, Private RDS, Secrets Manager, Private S3, `gitleaks`/`gosec`/`govulncheck`
- [ ] **Week 3 (Days 15–21):** Distroless Docker, Trivy, ECR, GitHub OIDC, Full DevSecOps CI/CD, OWASP ZAP
- [ ] **Week 4 (Days 22–30):** CloudWatch, CloudTrail/GuardDuty, ALB/WAF, Terraform + Checkov, `aws-sec-audit` CLI, LinkedIn Launch
- [ ] **Month 2:** Pass **AWS Solutions Architect – Associate (`SAA-C03`)** + **Terraform Associate**
