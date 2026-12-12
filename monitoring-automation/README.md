# Automated system restart alerts

Academic lab case study (ASIR, P3).

## Implementation

- Created a Bash script to report restarts and implemented startup automation with rc.local and systemd.
- Integrated Discord notifications and improved the details included in alerts.

## Validation documented in the lab

- Documented normal reboot tests and simulated unexpected shutdown tests in a lab.
- Verified detailed alert delivery after an unexpected restart.

## Conceptual architecture

```mermaid
flowchart LR
 S[System startup] --> B[Bash reporting script]
 B --> A[Notification service]
 A --> D[Discord channel]
```

The diagram is a simplified representation, not a live network map. Original configurations, screenshots, credentials and traffic captures are intentionally omitted. This case study is documentation, not a tested deployment package.
