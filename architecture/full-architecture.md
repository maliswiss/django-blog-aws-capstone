# Full AWS Architecture

## Complete topology

```mermaid
graph TB
    INTERNET[Internet]

    subgraph "VPC (2 Availability Zones)"
        subgraph "Public Subnets"
            ALB[Application Load Balancer]
            NAT[NAT Gateway]
        end

        subgraph "Private Subnets - Web"
            ASG1[EC2 Django AZ-a]
            ASG2[EC2 Django AZ-b]
        end

        subgraph "Private Subnets - Data"
            RDS[(RDS MySQL<br/>Multi-AZ)]
        end
    end

    S3[(S3 Bucket<br/>media)]
    CFMEDIA[CloudFront<br/>media CDN]
    LAMBDA[Lambda<br/>upload logger]
    DDB[(DynamoDB)]
    SSM[SSM Parameter Store<br/>DB credentials]

    INTERNET --> ALB
    ALB --> ASG1
    ALB --> ASG2
    ASG1 --> RDS
    ASG2 --> RDS
    ASG1 -.->|read secrets| SSM
    ASG1 -->|store media| S3
    ASG1 -.->|outbound updates| NAT
    NAT --> INTERNET
    S3 --> CFMEDIA
    CFMEDIA --> INTERNET
    S3 -->|event| LAMBDA
    LAMBDA --> DDB

    classDef aws fill:#FF9900,stroke:#fff,color:#000
    class ALB,NAT,ASG1,ASG2,RDS,S3,CFMEDIA,LAMBDA,DDB,SSM aws
```

## Service inventory

| Service | Role | Why this service |
|---------|------|------------------|
| **ALB** | Entry point, traffic distribution | High availability across AZs |
| **Auto Scaling Group** | Run Django instances | Scale with load, self-heal |
| **EC2** | Compute for Django | Where the app runs |
| **RDS MySQL** | Relational database | Managed, backed up, Multi-AZ |
| **S3** | Object storage for media | Durable, cheap, scalable |
| **CloudFront** | CDN for media | Fast global delivery |
| **Lambda** | Event processing | Serverless, runs on S3 events |
| **DynamoDB** | NoSQL metadata store | Fast writes, schema-flexible |
| **SSM Parameter Store** | Secrets management | DB credentials out of code |
| **NAT Gateway** | Outbound internet for private subnets | Updates without exposing instances |
| **VPC** | Network isolation | Security boundary |

## Why this many services?

Each service does one thing well:

- **Don't run a database on EC2** when RDS handles backups, patching, failover
- **Don't store uploads on EC2 disk** when S3 is durable and instances are ephemeral
- **Don't serve media from EC2** when CloudFront caches globally
- **Don't poll for new uploads** when S3 events + Lambda react instantly
- **Don't hardcode secrets** when SSM manages them securely

This is the AWS philosophy: **managed services over self-managed**, **event-driven
over polling**, **stateless compute over stateful**.

## Data flow: a user writes a blog post with an image

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant ALB as Load Balancer
    participant D as Django (EC2)
    participant RDS as RDS
    participant S3 as S3
    participant L as Lambda
    participant DDB as DynamoDB

    U->>ALB: POST /blog/new (text + image)
    ALB->>D: Route to healthy instance
    D->>RDS: INSERT blog post (text, metadata)
    D->>S3: Upload image via django-storages
    S3->>L: ObjectCreated event
    L->>DDB: Log {filename, timestamp, event}
    D->>ALB: Redirect to new post
    ALB->>U: 302 → /blog/123
    U->>ALB: GET /blog/123
    ALB->>D: Route
    D->>RDS: SELECT post
    D->>U: HTML with CloudFront image URL
```

The text lives in RDS, the image in S3 (served via CloudFront), and the upload
is logged in DynamoDB — each piece of data in the store best suited for it.
