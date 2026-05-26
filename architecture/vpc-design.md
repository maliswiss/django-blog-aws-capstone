# VPC Network Design

## Subnet layout

```mermaid
graph TB
    IGW[Internet Gateway]

    subgraph "VPC 10.0.0.0/16"
        subgraph "AZ a"
            PUBA[Public Subnet a<br/>10.0.1.0/24]
            PRIVA[Private Subnet a<br/>10.0.11.0/24]
            DATAA[Data Subnet a<br/>10.0.21.0/24]
        end
        subgraph "AZ b"
            PUBB[Public Subnet b<br/>10.0.2.0/24]
            PRIVB[Private Subnet b<br/>10.0.12.0/24]
            DATAB[Data Subnet b<br/>10.0.22.0/24]
        end
    end

    IGW --- PUBA
    IGW --- PUBB

    classDef pub fill:#d4edda,stroke:#363
    classDef priv fill:#fff3cd,stroke:#e6a700
    classDef data fill:#f8d7da,stroke:#c00
    class PUBA,PUBB pub
    class PRIVA,PRIVB priv
    class DATAA,DATAB data
```

## What lives where

| Subnet type | Contents | Internet access |
|-------------|----------|-----------------|
| **Public** | ALB, NAT Gateway | Inbound + outbound (via IGW) |
| **Private (web)** | EC2 Django instances | Outbound only (via NAT) |
| **Data** | RDS MySQL | None (fully isolated) |

## Why three subnet tiers?

### Public subnets
Only the **ALB** and **NAT Gateway** live here. These need to be reachable
from / reach the internet. The ALB receives user traffic; the NAT lets private
instances download updates.

### Private (web) subnets
The **Django EC2 instances** live here. They have **no public IP**. Users
can't reach them directly — only through the ALB. They reach the internet for
package updates **outbound only**, via the NAT Gateway.

### Data subnets
**RDS** lives here, completely isolated. No internet route at all. Only the
web tier (via security groups) can reach the database on port 3306.

## The security progression

```
Internet → [IGW] → Public (ALB) → Private (web) → Data (RDS)
            can      reachable      no inbound      no internet
            reach    from net       from net        at all
```

Each step inward is more protected. A compromise of the ALB doesn't
automatically grant database access — the attacker would still need to get
through the web tier and the database security group.

## Multi-AZ for resilience

Everything is duplicated across **two Availability Zones**:

- If AZ-a fails, the ALB routes all traffic to AZ-b
- The Auto Scaling Group launches replacement instances in the healthy AZ
- RDS (Multi-AZ) fails over to its standby in AZ-b

This is the difference between "we had an outage" and "AWS lost a datacenter
and nobody noticed."

## NAT Gateway: outbound without inbound

Private instances need to download OS updates, pip packages, pull code from
GitHub — all **outbound** connections. But they must not be **reachable** from
the internet.

The NAT Gateway solves this:
- Private instance → NAT → Internet (outbound works)
- Internet → NAT → private instance (blocked; NAT has no inbound rules)

It's a one-way valve for internet access.

## Cost note

NAT Gateways aren't free (~$32/month + data processing). For a lab, you can:
- Use a **NAT instance** (a t2.micro running NAT) instead — cheaper but you manage it
- Or put web instances in public subnets with strict security groups (less ideal but works for learning)

For production, the managed NAT Gateway is worth the cost for reliability.
