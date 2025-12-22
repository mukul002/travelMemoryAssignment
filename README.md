# Travel Memory Application – AWS Deployment


## 1. Project Overview

Travel Memory is a **full‑stack MERN application** deployed on AWS using **EC2, Application Load Balancers, ACM, and Cloudflare DNS**.

* **Frontend**: React + Nginx
* **Backend**: Node.js + Express + Nginx reverse proxy
* **Database**: MongoDB (external cluster)
* **High availability**: Multiple EC2 instances behind ALBs
* **Security**: HTTPS using AWS ACM certificates
* **DNS & CDN**: Cloudflare

---

## 2. High‑Level Architecture

**Request Flow**:

User → Cloudflare DNS → Frontend ALB → Frontend EC2 (Nginx + React) → Backend ALB → Backend EC2 (Nginx + Node.js) → MongoDB

📸 **Architecture Diagram**
will paste

---

## 3. EC2 Instance Setup (Initial Instances)

We created **two EC2 instances initially**:

* 1 Frontend EC2
* 1 Backend EC2

### Frontend EC2

* Installed Node.js & npm
* Built React application
* Installed **Nginx**
* Configured Nginx to serve React build

📸 **Frontend EC2 setup**

<img width="731" height="61" alt="Screenshot 2025-12-23 at 4 08 28 AM" src="https://github.com/user-attachments/assets/b5ee7591-dcaa-41d7-88ad-9ff3f4c153d8" />

<img width="2518" height="1282" alt="image" src="https://github.com/user-attachments/assets/033286d6-2d22-431c-937e-43a5ba665ed6" />



### Backend EC2

* Installed Node.js
* Ran backend service on port `3001`
* Installed **Nginx** as reverse proxy
* Nginx forwarded traffic → `localhost:3001`

📸 **Backend EC2 setup**

<img width="2518" height="1282" alt="image" src="https://github.com/user-attachments/assets/bdb2c019-4d29-4ef4-b4fa-aa97b23704aa" />

<img width="414" height="366" alt="image" src="https://github.com/user-attachments/assets/db48704a-702a-4133-a3c9-421750545f22" />



---

## 4. AMI Creation & Scaling

To achieve high availability:

* Created **AMI** from Frontend EC2
* Created **AMI** from Backend EC2
* Launched **one more instance from each AMI**

Final count:

* **2 Frontend EC2 instances**
* **2 Backend EC2 instances**

📸 **AMI creation & new instances**

<img width="1253" height="244" alt="Screenshot 2025-12-23 at 4 34 20 AM" src="https://github.com/user-attachments/assets/a0066c3a-1e2c-4c68-8453-069f4eeb12d3" />



---

## 5. Target Groups

Two target groups were created:

### Frontend Target Group

* Protocol: HTTP
* Port: 80
* Targets: 2 Frontend EC2 instances

📸 **Frontend target group healthy**

<img width="1272" height="736" alt="Screenshot 2025-12-23 at 4 33 17 AM" src="https://github.com/user-attachments/assets/8c65efee-1b2a-45a5-8982-77a9ffd8cc6a" />


### Backend Target Group

* Protocol: HTTP
* Port: 3001
* Targets: 2 Backend EC2 instances

📸 **Backend target group healthy**
<img width="1251" height="754" alt="Screenshot 2025-12-23 at 4 33 46 AM" src="https://github.com/user-attachments/assets/cfd0844f-d245-43f0-b3f6-985dc72e2a52" />



---

## 6. Application Load Balancers (ALB)

We created **two Application Load Balancers**:

### Backend ALB

* Listener: HTTPS : 443
* ACM Certificate: `backend.mukulp.site`
* Forward → Backend target group

📸 **Backend ALB listener & certificate**
<img width="1255" height="718" alt="Screenshot 2025-12-23 at 4 31 56 AM" src="https://github.com/user-attachments/assets/c06a023f-c2e2-42f6-8dc9-7188cc2742ba" />


### Frontend ALB

* Listener: HTTPS : 443
* ACM Certificate: `www.mukulp.site`
* Forward → Frontend target group

📸 **Frontend ALB listener & certificate**

<img width="1467" height="787" alt="Screenshot 2025-12-23 at 4 31 18 AM" src="https://github.com/user-attachments/assets/0e4c9d70-be63-496b-94c8-157bdb2fcba5" />



---

## 7. SSL/TLS using AWS ACM

* Certificates were created in **AWS Certificate Manager (ACM)**
* Validation method: **DNS validation**
* ACM provided **CNAME records**
* These CNAME records were added in **Cloudflare DNS**

Certificates:

* `backend.mukulp.site`
* `www.mukulp.site`

📸 **ACM certificate issued**

<img width="1243" height="751" alt="Screenshot 2025-12-23 at 4 20 22 AM" src="https://github.com/user-attachments/assets/022a79f9-7501-4ddb-a8ea-2aa0207021b8" />

<img width="1204" height="706" alt="Screenshot 2025-12-23 at 4 21 19 AM" src="https://github.com/user-attachments/assets/c4dc23c6-1a04-4167-9215-40810c265ea4" />



---

## 8. Cloudflare DNS Configuration

### Nameserver Setup

Domain registrar (Namecheap) was updated to use:

* `aaden.ns.cloudflare.com`
* `dina.ns.cloudflare.com`



📸 **Final Cloudflare DNS records**

<img width="2326" height="1088" alt="image" src="https://github.com/user-attachments/assets/12e5e84f-12af-4ea3-9fca-76673045f15d" />


> ⚠️ **Proxy is OFF (DNS only)** because TLS termination is done at ALB, not Cloudflare.

---


## 10. Final Working URLs

* **Frontend**: [https://www.mukulp.site](https://www.mukulp.site)
* **Backend**: [https://backend.mukulp.site/hello](https://backend.mukulp.site/hello)

📸 **Frontend working**
<img width="1457" height="580" alt="Screenshot 2025-12-23 at 3 56 01 AM" src="https://github.com/user-attachments/assets/f3c93135-e26d-49bf-85d9-ca1f7a38e9bb" />

<img width="1465" height="910" alt="Screenshot 2025-12-23 at 3 56 17 AM" src="https://github.com/user-attachments/assets/f4a625d0-1606-4b5f-8903-b683dbcd802b" />



📸 **Backend working**

<img width="1441" height="117" alt="Screenshot 2025-12-23 at 1 30 12 AM" src="https://github.com/user-attachments/assets/d1e4dfac-8079-4237-bfbc-adf9e20dcbb9" />

** Database 
<img width="1198" height="654" alt="Screenshot 2025-12-23 at 4 35 00 AM" src="https://github.com/user-attachments/assets/aaace41a-ffc2-46bf-8d33-d585e2bae132" />



---


**Author**: Mukul Parmar
