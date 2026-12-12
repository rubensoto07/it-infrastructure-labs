# Remote systems administration

Academic lab case study (ASIR, P5).

## Implementation

- Compiled and configured Apache Guacamole Server, deployed its web interface with Tomcat and configured MariaDB.
- Created an SSH connection through Guacamole and investigated connection errors.
- Installed Cockpit and compared remote administration capabilities.

## Validation documented in the lab

- Documented SSH connection tests and troubleshooting.
- Tested remote administration through Cockpit.

## Conceptual architecture

```mermaid
flowchart LR
 B[Browser] --> G[Guacamole / Tomcat]
 G --> D[MariaDB]
 G --> GD[guacd]
 GD -->|SSH| L[Linux host]
 B --> C[Cockpit]
```

The diagram is a simplified representation, not a live network map. Original configurations, screenshots, credentials and traffic captures are intentionally omitted. This case study is documentation, not a tested deployment package.
