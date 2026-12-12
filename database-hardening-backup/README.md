# PostgreSQL hardening and disaster recovery

Academic lab case study (ASIR, P8).

## Implementation

- Installed PostgreSQL natively using Bash and deployed a second environment with Docker Compose.
- Configured database access, permissions and server hardening; created a sample SQL database.
- Developed Python backup and restore scripts and scheduled tasks with cron.
- Explored encrypted backups, Restic, Duplicati and pgBackRest including WAL archiving.

## Validation documented in the lab

- Verified database permissions and service state.
- Documented remote backup verification and full, differential and incremental pgBackRest backups.

## Conceptual architecture

```mermaid
flowchart LR
 DB[PostgreSQL] --> B[Backup process]
 B --> R[Backup repository]
 R --> T[Restore / verification]
 C[Cron] --> B
```

The diagram is a simplified representation, not a live network map. Original configurations, screenshots, credentials and traffic captures are intentionally omitted. This case study is documentation, not a tested deployment package.
