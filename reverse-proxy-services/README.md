# Reverse proxies, TLS and containerized IT services

Academic lab case study (ASIR, P12).

## Implementation

- Configured Apache behind Nginx with HTTPS and restricted direct backend access.
- Configured authenticated WebDAV and reverse proxy access.
- Worked with Docker images, bridge networks, persistent volumes and bind mounts.
- Integrated Nginx Proxy Manager, Uptime Kuma and osTicket; documented support-ticket workflows.

## Validation documented in the lab

- Verified HTTPS and WebDAV access, volume persistence and container networking.
- Created and resolved a test ticket; documented certificate management.

## Conceptual architecture

```mermaid
flowchart LR
 C[Client] -->|HTTPS| P[Reverse proxy]
 P --> A[Apache / WebDAV]
 P --> U[Uptime Kuma]
 P --> O[osTicket]
 O --> D[MariaDB]
```

The diagram is a simplified representation, not a live network map. Original configurations, screenshots, credentials and traffic captures are intentionally omitted. This case study is documentation, not a tested deployment package.
