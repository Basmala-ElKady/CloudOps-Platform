<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,45:123B65,100:00B8D9&height=220&section=header&text=CAR%20CALLING&fontSize=65&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Cloud-Native%20Car%20Rental%20Platform&descAlignY=62&descSize=20" alt="Car Calling"/>

<a href="#-project-demonstration">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1200&color=00B8D9&center=true&vCenter=true&width=750&lines=Find+your+next+ride.;List+your+car.+Manage+your+bookings.;Powered+by+AWS+and+Docker.;Three+containers.+One+connected+platform." alt="Car Calling features"/>
</a>

<br/>

![AWS](https://img.shields.io/badge/AWS-Cloud%20Infrastructure-FF9900?style=for-the-badge&logo=icloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

<br/>

**A full-stack car rental platform deployed on AWS using Docker Compose, private object storage, persistent database storage, and automated infrastructure configuration.**

[Watch Demo](#-project-demonstration) ·
[Architecture](#-cloud-architecture) ·
[Quick Start](#-quick-start) ·
[Documentation](#-documentation)

</div>

---

## 🎬 Project Demonstration

<div align="center">

### See Car Calling in action

<a href="https://github.com/AmrKhaledShawky/CarCalling_CloudOpsVersion/blob/main/screen%20shots/Cloud%20Demo%20Final.mp4">
  <img src="./Car-Calling/frontend/src/assets/landing/hero.png" width="550" alt="Click to watch the Car Calling cloud demonstration"/>
</a>

<br/><br/>

<a href="https://github.com/AmrKhaledShawky/CarCalling_CloudOpsVersion/blob/main/screen%20shots/Cloud%20Demo%20Final.mp4">
  <img src="https://img.shields.io/badge/▶%20WATCH%20FULL%20DEMO-E53935?style=for-the-badge&logo=youtube&logoColor=white" height="46" alt="Watch full demonstration"/>
</a>

<a href="https://github.com/AmrKhaledShawky/CarCalling_CloudOpsVersion/raw/refs/heads/main/screen%20shots/Cloud%20Demo%20Final.mp4">
  <img src="https://img.shields.io/badge/Download%20Video-0969DA?style=for-the-badge&logo=github&logoColor=white" height="46" alt="Download demonstration"/>
</a>

<br/><br/>

*Click the image or the button above to open the recorded demonstration.*

</div>

---

## 🚘 About the Project

Car Calling connects vehicle owners with people looking to rent a car.

Owners can publish vehicles, manage availability and respond to rental requests. Renters can browse available cars, submit reservations and track their booking status.

The project also demonstrates the engineering required to deploy, secure, operate and troubleshoot a containerized application in a cloud environment.

<table>
<tr>
<td width="33%" valign="top">

### 🔵 Renters

- Create an account
- Browse available cars
- View vehicle details
- Request a booking
- Track reservations

</td>
<td width="33%" valign="top">

### 🟢 Car Owners

- Publish vehicles
- Upload photographs
- Manage listings
- Confirm reservations
- Review rental history

</td>
<td width="33%" valign="top">

### 🟣 Administrators

- Access the dashboard
- Manage platform data
- Review user activity
- Monitor rental operations

</td>
</tr>
</table>

---

## ☁️ Cloud Architecture

The application runs on a Linux EC2 instance inside a custom AWS Virtual Private Cloud.

```mermaid
flowchart TB
    USER(["👤 Owners and Renters"])

    subgraph AWS["AWS Cloud • us-east-1"]
        IGW["Internet Gateway"]

        subgraph VPC["VPC • 10.42.0.0/16"]
            subgraph PUBLIC["Public Subnet • 10.42.1.0/24"]
                SG["Security Group"]

                subgraph EC2["Amazon EC2 • t3.small"]
                    FRONT["Nginx + React<br/>Port 8080"]
                    API["Express + Node.js<br/>Port 5001"]
                    DB[("MongoDB<br/>Port 27017")]
                end
            end

            subgraph PRIVATE["Private Subnet • 10.42.2.0/24"]
                FUTURE["Reserved for future internal services"]
            end
        end

        EBS[("Encrypted EBS<br/>MongoDB Data")]
        S3[("Private S3 Bucket<br/>Vehicle Photos")]
        IAM["IAM Instance Role"]
        SSM["Systems Manager"]
    end

    USER -->|HTTP| IGW
    IGW --> SG
    SG -->|Host port 80| FRONT
    FRONT -->|API requests| API
    API -->|Database queries| DB
    DB -->|Persistent files| EBS
    API -->|HTTPS| S3
    IAM -.->|Temporary permissions| API
    SSM -.->|Administration| EC2

    classDef compute fill:#1565C0,stroke:#64B5F6,color:#fff
    classDef storage fill:#087F5B,stroke:#63E6BE,color:#fff
    classDef security fill:#6741D9,stroke:#B197FC,color:#fff
    classDef network fill:#C2410C,stroke:#FDBA74,color:#fff

    class FRONT,API compute
    class DB,EBS,S3 storage
    class IAM,SG,SSM security
    class IGW network
```

### Infrastructure overview

| Component | Configuration | Responsibility |
|---|---|---|
| 🌎 AWS Region | `us-east-1` | Deployment region |
| 📍 Availability Zone | `us-east-1a` | Recorded workload placement |
| 🖥️ EC2 | `t3.small` | Application host |
| 🐧 Operating system | Amazon Linux 2023 | Linux runtime |
| 🌐 VPC | `10.42.0.0/16` | Network boundary |
| 🟦 Public subnet | `10.42.1.0/24` | EC2 placement |
| 🟩 Private subnet | `10.42.2.0/24` | Future internal services |
| 💾 EBS | 4 GiB encrypted gp3 | Database persistence |
| 🪣 S3 | Private, versioned bucket | Vehicle photographs |
| 🔐 IAM | Instance profile | AWS workload permissions |
| ⚙️ CloudFormation | YAML template | Infrastructure deployment |
| 🛠️ Systems Manager | SSM | Remote administration |

> [!NOTE]
> The AWS deployment uses a temporary Learner Lab environment. Public addresses and service availability can change between sessions. The recorded demonstration remains available through this repository.

---

## 🧰 Technology Stack

<div align="center">

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

### Backend and Database

![Node](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-24292E?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-7B1FA2?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

### Cloud and DevOps

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=icloud&logoColor=FF9900)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnubash&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 🐳 Docker Architecture

Car Calling uses three cooperating containers managed through Docker Compose.

```mermaid
flowchart LR
    Browser(["Browser"])
    Nginx["React + Nginx<br/>frontend:8080"]
    Express["Node.js + Express<br/>backend:5001"]
    Mongo[("MongoDB<br/>mongo:27017")]
    Storage[("Persistent Storage")]

    Browser -->|HTTP| Nginx
    Nginx -->|app network| Express
    Express -->|internal database network| Mongo
    Mongo --> Storage

    style Nginx fill:#00796B,color:#fff,stroke:#4DB6AC
    style Express fill:#1565C0,color:#fff,stroke:#64B5F6
    style Mongo fill:#2E7D32,color:#fff,stroke:#81C784
    style Storage fill:#6A1B9A,color:#fff,stroke:#BA68C8
```

| Service | Runtime | Internal port | Host publication |
|---|---|---:|---|
| `frontend` | Nginx 1.28 Alpine | 8080 | 5173 locally or 80 on AWS |
| `backend` | Node.js 22 Alpine | 5001 | Internal only |
| `mongo` | MongoDB 7.0 | 27017 | Internal only |

### Engineering improvements

- **Multi-stage builds** keep development dependencies outside the frontend runtime image.
- **Non-root execution** reduces application process privileges.
- **Health-based startup** waits for dependencies before starting downstream services.
- **Dependency caching** reduces unnecessary package installation during rebuilds.
- **Restart policies** recover exited containers unless manually stopped.
- **Internal networking** keeps MongoDB accessible through the application network design.
- **Persistent storage** preserves database records across container recreation.

### 📊 Measured image optimization

| Frontend image | Size |
|---|---:|
| Original Vite development image | 561.6 MB |
| Multi-stage Nginx image | 55.5 MB |
| Space saved | 506.1 MB |

```text
Original    ████████████████████████████████████████  561.6 MB
Optimized   ████                                       55.5 MB
```

<div align="center">

![Optimization](https://img.shields.io/badge/IMAGE%20SIZE%20REDUCTION-90.1%25-00A86B?style=for-the-badge)

</div>

Measurements were collected using Docker image inspection on Linux/amd64.

---

## 🚀 Quick Start

### 1. Prerequisites

- Git
- Docker Engine or Docker Desktop
- Docker Compose v2
- Docker Buildx
- OpenSSL

### 2. Clone the repository

```bash
git clone https://github.com/AmrKhaledShawky/CarCalling_CloudOpsVersion.git

cd CarCalling_CloudOpsVersion/Car-Calling
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

Generate an independent random value for each secret.

```bash
openssl rand -hex 32
```

Configure the following variables inside `.env`.

| Variable | Purpose |
|---|---|
| `MONGO_ROOT_PASSWORD` | MongoDB initialization |
| `MONGO_APP_PASSWORD` | Application database access |
| `JWT_SECRET` | Access token signing |
| `JWT_REFRESH_SECRET` | Refresh token signing |
| `APP_PORT` | Published frontend port |
| `APP_BIND_ADDRESS` | Host binding address |
| `APP_ORIGIN` | Browser-facing application URL |

> [!WARNING]
> Keep `.env` private. Never commit passwords, AWS credentials, access tokens or private keys.

### 4. Build and start the application

```bash
docker compose up -d --build --wait
```

### 5. Verify the services

```bash
docker compose ps
```

```bash
curl http://localhost:5173/api/health
```

### 6. Open the application

| Service | Address |
|---|---|
| 🟢 Application | [localhost:5173](http://localhost:5173) |
| 🔵 API Health | [API Health Check](http://localhost:5173/api/health) |
| 🟣 Vehicle API | [Public Cars API](http://localhost:5173/api/public/cars) |

The local deployment can run without an AWS account.

---

## 🔄 Application Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Owner
    actor Renter
    participant Web as React and Nginx
    participant API as Express API
    participant DB as MongoDB
    participant S3 as Private S3

    Owner->>Web: Publish a vehicle
    Web->>API: Submit listing and photograph
    API->>S3: Upload photograph
    S3-->>API: Object key
    API->>DB: Store vehicle details

    Renter->>Web: Browse vehicles
    Web->>API: Request available cars
    API->>DB: Retrieve listings
    DB-->>API: Vehicle records
    API-->>Web: Available vehicles

    Renter->>Web: Request reservation
    Web->>API: Submit booking
    API->>DB: Save pending booking

    Owner->>Web: Confirm reservation
    Web->>API: Approve booking
    API->>DB: Update booking status

    Renter->>Web: Refresh reservations
    Web->>API: Retrieve booking
    API-->>Web: Confirmed
```

---

## 🔐 Security and Data Protection

| Protection | Implementation |
|---|---|
| Authentication | JWT access and refresh tokens |
| Authorization | Role and ownership checks |
| Database isolation | Internal Docker network |
| Network access | Restricted AWS security group rules |
| Object protection | S3 Block Public Access |
| Data encryption | Encrypted EBS and S3 storage |
| Object recovery | S3 versioning |
| AWS authentication | EC2 instance profile |
| Configuration | Environment files outside Git |
| Container privileges | Non-root application processes |

> [!IMPORTANT]
> The recorded deployment is an educational cloud environment. HTTPS, additional recovery validation and production-grade availability planning are required before handling real customer data.

---

## 💾 Storage Strategy

### Amazon EBS

MongoDB stores its persistent database files on a dedicated encrypted EBS volume.

```text
/srv/car-calling-data/
├── mongodb/       → /data/db
└── configdb/      → /data/configdb
```

The deployment verifies the expected filesystem before launching the containers.

### Amazon S3

Vehicle photographs are stored in a private, versioned S3 bucket.

```text
listing-photos/
├── vehicle-image-1.jpg
├── vehicle-image-2.png
└── vehicle-image-3.webp
```

The API validates uploads, generates unique object keys and retrieves photographs through authorized AWS access.

| Feature | EBS | S3 |
|---|---|---|
| Storage type | Block | Object |
| Project usage | MongoDB files | Vehicle photos |
| Encryption | Enabled | Enabled |
| Recovery mechanism | Snapshots | Object versioning |
| Access method | Mounted filesystem | AWS SDK |

---

## 🛠️ Operations and Troubleshooting

<details>
<summary><strong>🟢 View running containers</strong></summary>

```bash
docker compose ps
```

</details>

<details>
<summary><strong>🔵 Inspect application logs</strong></summary>

```bash
docker compose logs --tail=50 frontend backend mongo
```

</details>

<details>
<summary><strong>🟠 Restart the backend</strong></summary>

```bash
docker compose restart backend
docker compose up -d --wait
```

</details>

<details>
<summary><strong>🟣 Recreate the backend container</strong></summary>

```bash
docker compose up -d --force-recreate --no-deps backend
docker compose up -d --wait
```

</details>

<details>
<summary><strong>🔴 Stop the local deployment</strong></summary>

```bash
docker compose down
```

The named database volumes remain available for the next startup.

</details>

---

## 🧪 Testing and Validation

| Test | Recorded outcome |
|---|---|
| Application deployment on EC2 | ✅ Verified |
| Owner vehicle creation | ✅ Verified |
| Renter booking and owner confirmation | ✅ Verified |
| Three healthy Docker services | ✅ Verified |
| Private S3 photograph retrieval | ✅ Verified |
| S3 previous-version recovery | ✅ Verified |
| Anonymous S3 access denial | ✅ Verified |
| Database persistence after local recreation | ✅ Verified locally |
| Backend failure and recovery | ✅ Verified locally |
| EBS snapshot restoration | 🟡 Further evidence required |
| Complete AWS network boundary validation | 🟡 Further evidence required |

---

## 📸 Deployment Evidence

<table>
<tr>
<td width="50%" align="center">

**EC2 and CloudFormation**

<img src="./screen%20shots/02-stack-and-ec2.jpg" width="100%" alt="EC2 deployment"/>

</td>
<td width="50%" align="center">

**CloudFormation Resources**

<img src="./screen%20shots/04-cloudformation-resources.jpg" width="100%" alt="CloudFormation resources"/>

</td>
</tr>
<tr>
<td width="50%" align="center">

**Storage and Networking**

<img src="./screen%20shots/06-ebs-vpc-s3.jpg" width="100%" alt="Storage configuration"/>

</td>
<td width="50%" align="center">

**Docker Health Checks**

<img src="./screen%20shots/07-production-compose-health.jpg" width="100%" alt="Healthy Docker containers"/>

</td>
</tr>
</table>

<div align="center">

[![View Evidence](https://img.shields.io/badge/View%20All%20Screenshots-0969DA?style=for-the-badge&logo=github&logoColor=white)](./screen%20shots/)

</div>

---

## 📂 Repository Structure

```text
CarCalling_CloudOpsVersion/
│
├── README.md
│
├── Car-Calling/
│   ├── frontend/
│   │   ├── src/
│   │   ├── Dockerfile
│   │   ├── nginx.conf
│   │   └── .dockerignore
│   │
│   ├── backend/
│   │   ├── src/
│   │   ├── server.js
│   │   ├── Dockerfile
│   │   └── .dockerignore
│   │
│   ├── cloud/
│   │   └── aws/
│   │       ├── stack.yaml
│   │       ├── infra.sh
│   │       ├── deploy.sh
│   │       └── app.env.example
│   │
│   ├── docs/
│   ├── compose.yaml
│   ├── compose.aws.yaml
│   ├── .env.example
│   └── ReadMe.md
│
└── screen shots/
    ├── Cloud Demo Final.mp4
    └── Deployment evidence
```

---

## 📚 Documentation

| Resource | Description |
|---|---|
| 📘 [Application README](./Car-Calling/ReadMe.md) | Installation and Docker operations |
| 📕 [Student Project Guide](./Car-Calling/docs/car-calling-student-guide.pdf) | Detailed educational documentation |
| ☁️ [AWS Deployment Guide](./Car-Calling/docs/aws-deployment.md) | Infrastructure and deployment procedures |
| 🐳 [Container Design](./Car-Calling/docs/container-layout-decision.md) | Architecture decisions and measurements |
| ⚙️ [CloudFormation Template](./Car-Calling/cloud/aws/stack.yaml) | Infrastructure as code |
| 🛠️ [Infrastructure Automation](./Car-Calling/cloud/aws/infra.sh) | AWS CLI operations |
| 🚀 [Deployment Script](./Car-Calling/cloud/aws/deploy.sh) | Application release automation |
| 📸 [Cloud Evidence](./screen%20shots/) | AWS implementation screenshots |
| 🎬 [Final Demonstration](./screen%20shots/Cloud%20Demo%20Final.mp4) | Recorded project walkthrough |

---

## 💰 Cloud Cost Awareness

The infrastructure was designed for an educational AWS environment with a limited budget.

- A single EC2 instance hosts the application.
- No NAT Gateway is required.
- No dedicated load balancer is required.
- No Elastic IP is required.
- EBS storage is sized for the demonstration workload.
- Compute resources can be stopped after demonstrations.
- Retained storage, snapshots and S3 versions require separate cost monitoring.

---

## 🔮 Future Improvements

- [ ] HTTPS and custom domain integration
- [ ] Automated CI/CD deployment
- [ ] Dedicated monitoring dashboards
- [ ] Automated database backup and restore validation
- [ ] Multi-Availability Zone resilience
- [ ] Additional integration and performance tests

---

<div align="center">

## ☁️ Car Calling

**CSE363 — Cloud Computing Project**

Built with React, Node.js, MongoDB, Docker and AWS.

[![Watch Demo](https://img.shields.io/badge/Watch%20Our%20Demo-E53935?style=for-the-badge&logo=youtube&logoColor=white)](./screen%20shots/Cloud%20Demo%20Final.mp4)
[![Documentation](https://img.shields.io/badge/Read%20Documentation-0969DA?style=for-the-badge&logo=readthedocs&logoColor=white)](./Car-Calling/docs/)

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1500&color=00B8D9&center=true&vCenter=true&width=600&lines=Thank+you+for+exploring+Car+Calling!;From+local+containers+to+the+AWS+cloud." alt="Thank you"/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,45:123B65,100:00B8D9&height=120&section=footer" alt=""/>

</div>
