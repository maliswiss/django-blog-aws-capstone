# 📝 Django Blog — AWS Capstone (ALB, ASG, RDS, S3, CloudFront, Lambda, DynamoDB)

> **A Django blog application deployed across a full AWS architecture: Auto Scaling Group behind an Application Load Balancer, RDS for the database, S3 + CloudFront for media, and a Lambda function that logs S3 uploads to DynamoDB. The capstone that ties every AWS service together.**

[![Django](https://img.shields.io/badge/Django-3.1-092E20?style=flat-square&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![AWS RDS](https://img.shields.io/badge/RDS-MySQL-527FFF?style=flat-square&logo=amazonrds&logoColor=white)](https://aws.amazon.com/rds/)
[![AWS S3](https://img.shields.io/badge/S3-569A31?style=flat-square&logo=amazons3&logoColor=white)](https://aws.amazon.com/s3/)
[![CloudFront](https://img.shields.io/badge/CloudFront-8C4FFF?style=flat-square&logo=amazoncloudfront&logoColor=white)](https://aws.amazon.com/cloudfront/)
[![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)](https://aws.amazon.com/lambda/)
[![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)](https://aws.amazon.com/dynamodb/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

---

## 📖 Engineering Notes — MALI GIBB Informatik HF

This is the **capstone project** of my AWS + DevOps training — it brings
together every service from the earlier projects into one coherent
architecture. A Django blog application where users register, write posts, and
upload images/videos.

The interesting part isn't the blog (Django ships most of that). It's the
**deployment architecture**: how the application tier, database tier, media
storage, CDN, and an event-driven Lambda all fit together on AWS, deployed via
Infrastructure as Code.

### 🎯 Project Goals

- Deploy a **Django** application on a multi-tier AWS architecture
- **ALB + Auto Scaling Group** for the web tier (high availability)
- **RDS MySQL** for relational data (users, posts, comments)
- **S3** for user-uploaded media (images, videos)
- **CloudFront** in front of S3 for fast global media delivery
- **Lambda + DynamoDB** — every S3 upload triggers a Lambda that logs metadata to DynamoDB
- Read DB credentials securely from **SSM Parameter Store** (never hardcoded)
- Isolate everything in a custom **VPC** with public/private subnets

### 🛠️ What I Built

| Layer | Service | Purpose |
|-------|---------|---------|
| **Web** | Django on EC2 (Auto Scaling Group) | Application logic |
| **Load balancing** | Application Load Balancer | Distribute traffic across AZs |
| **Database** | RDS MySQL | Users, blog posts, comments |
| **Media storage** | S3 | User-uploaded images and videos |
| **CDN** | CloudFront | Fast global delivery of media |
| **Event processing** | Lambda | Triggered on S3 upload |
| **Metadata store** | DynamoDB | Logs each uploaded object |
| **Secrets** | SSM Parameter Store | DB username/password |
| **Networking** | VPC, public/private subnets | Network isolation |

### 🧠 Key Technical Learnings

- **`django-storages` + `boto3`** — Django can store media directly in S3 with the `storages` backend, no local disk
- **SSM Parameter Store for secrets** — `boto3 ssm.get_parameter(WithDecryption=True)` keeps DB credentials out of source
- **`python-decouple`** — reads `SECRET_KEY` and config from environment, not hardcoded
- **S3 event → Lambda** — uploading an object emits an event; Lambda receives it and writes metadata to DynamoDB
- **DynamoDB for unstructured logs** — perfect for "log every upload" where the schema is simple and write-heavy
- **collectstatic** — Django gathers all static files; with S3 storage they go to the bucket, served via CloudFront
- **Private subnets** — web + DB tiers have no public IP; only the ALB is internet-facing

### 🧩 Problems I Solved

| Problem | Root Cause | Solution |
|---------|-----------|----------|
| DB credentials in `settings.py` | Hardcoded secrets | Moved to SSM Parameter Store, read via boto3 |
| `SECRET_KEY` exposed in source | Django default puts it in settings | Used `python-decouple` to read from env |
| Uploaded media lost on instance termination | Stored on local EC2 disk | Switched to S3 via `django-storages` |
| Media slow for distant users | Served directly from S3 | Added CloudFront in front of the bucket |
| No record of what was uploaded | No tracking | S3 event → Lambda → DynamoDB metadata log |
| `mysqlclient` install failed on EC2 | Missing system libs | Added `default-libmysqlclient-dev` + `python3-dev` in bootstrap |

---

## 🗂️ Repository Structure

```
django-blog-aws-capstone/
│
├── 📁 src/
│   ├── settings.py               ← Django settings (SSM secrets, S3 storage)
│   ├── lambda_function.py        ← S3-upload → DynamoDB logger
│   └── requirements.txt          ← Django, boto3, django-storages, etc.
│
├── 📁 cloudformation/
│   └── userdata.sh               ← EC2 bootstrap (pull code, migrate, run)
│
├── 📁 architecture/
│   ├── full-architecture.md      ← The complete AWS topology
│   ├── media-pipeline.md         ← S3 → Lambda → DynamoDB flow
│   └── vpc-design.md             ← Network layout
│
├── 📁 docs/
│   ├── deployment-guide.md
│   └── lessons-learned.md
│
├── 📁 screenshots/
│   └── README.md
│
├── 📄 .gitignore
├── 📄 LICENSE
└── 📄 README.md
```

> **Note:** This repo contains the **deployment-relevant** files (settings,
> Lambda, bootstrap, IaC). The full Django app source (models, views,
> templates) is the standard blog scaffolding; the engineering value here is
> the AWS architecture around it.

---

## 🏗️ Full Architecture

```mermaid
graph TB
    U[Users] --> CF_WEB[CloudFront / ALB]

    subgraph "VPC"
        subgraph "Public Subnets"
            ALB[Application Load Balancer]
        end

        subgraph "Private Subnets — Web Tier"
            EC2A[EC2 Django - AZ a]
            EC2B[EC2 Django - AZ b]
        end

        subgraph "Private Subnets — Data Tier"
            RDS[(RDS MySQL)]
        end
    end

    S3[(S3 Bucket<br/>media uploads)]
    CFM[CloudFront<br/>media CDN]
    LAMBDA[Lambda<br/>upload logger]
    DDB[(DynamoDB<br/>upload metadata)]

    CF_WEB --> ALB
    ALB --> EC2A
    ALB --> EC2B
    EC2A --> RDS
    EC2B --> RDS
    EC2A -->|upload media| S3
    S3 -->|served via| CFM
    CFM --> U
    S3 -->|ObjectCreated event| LAMBDA
    LAMBDA -->|put_item| DDB

    classDef aws fill:#FF9900,stroke:#fff,color:#000
    class ALB,EC2A,EC2B,RDS,S3,CFM,LAMBDA,DDB aws
```

See [`architecture/full-architecture.md`](./architecture/full-architecture.md) for the complete breakdown.

---

## 📦 The Media Upload Pipeline

The most interesting part — an **event-driven** flow:

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant D as Django (EC2)
    participant S3 as S3 Bucket
    participant L as Lambda
    participant DDB as DynamoDB
    participant CF as CloudFront

    U->>D: Upload blog image
    D->>S3: Store object (django-storages)
    S3->>S3: ObjectCreated event fires
    S3->>L: Trigger Lambda with event
    L->>L: Parse filename, timestamp, event type
    L->>DDB: put_item(metadata)
    Note over DDB: Upload now logged
    U->>CF: Later: view the image
    CF->>S3: Fetch (cache miss) / serve from edge
    CF->>U: Fast image delivery
```

See [`architecture/media-pipeline.md`](./architecture/media-pipeline.md).

---

## ⚡ Quick Start (Local Development)

```bash
cd src
pip install -r requirements.txt

# Set required environment variables
export SECRET_KEY="your-dev-secret-key"
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."

# Run migrations and start
python manage.py migrate
python manage.py runserver
```

> For local dev, you can use SQLite instead of RDS by adjusting `DATABASES`
> in `settings.py`.

See [`docs/deployment-guide.md`](./docs/deployment-guide.md) for the full AWS deployment.

---

## 🔐 Security Highlights

- **No hardcoded secrets** — DB credentials in SSM Parameter Store, `SECRET_KEY` via environment
- **Private subnets** — web and DB tiers not directly internet-accessible
- **S3 bucket** — private, served only through CloudFront
- **Security group chaining** — ALB → web → DB, each tier trusts only its neighbor
- **IAM roles** — EC2 and Lambda use roles, not access keys

---

## 📜 Course Context

- **Topic:** AWS capstone — full multi-service architecture
- **Programme:** HF Informatik (Plattformentwicklung) @ GIBB Bern
- **Workshop:** AWS + DevOps practical training (final project)

---

## 👤 Author

**MALI GIBB Informatik HF**
HF Informatik (Plattformentwicklung) @ GIBB Bern

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.

---

> **Important note:** AI tools were used to support parts of the documentation and boilerplate, as is common in modern development workflows. All content has been reviewed, verified, and any unclear sections were worked through for full understanding.