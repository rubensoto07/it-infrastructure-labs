# Cloud infrastructure and self-hosted services

Academic lab case study (ASIR, P9, P10).

## Implementation

- Created a virtual cloud network and instances in Oracle Cloud Infrastructure.
- Configured SSH access and deployed Nginx in Docker.
- Prepared an OVH VPS and deployed Nextcloud, PostgreSQL and Uptime Kuma with Docker Compose; configured DNS.

## Validation documented in the lab

- Checked container networks, ports and logs.
- Tested Nextcloud availability, a service outage and recovery using Uptime Kuma.

## Conceptual architecture

```mermaid
flowchart LR
 A[Administrator] -->|SSH| OCI[OCI instances]
 A -->|SSH| VPS[OVH VPS]
 VPS --> N[Nextcloud]
 N --> DB[PostgreSQL]
 VPS --> U[Uptime Kuma]
 U -. monitors .-> N
```

The diagram is a simplified representation, not a live network map. Original configurations, screenshots, credentials and traffic captures are intentionally omitted. This case study is documentation, not a tested deployment package.
