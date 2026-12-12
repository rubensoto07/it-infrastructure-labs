# Linux perimeter security and network routing

Academic lab case study (ASIR, P13).

## Implementation

- Configured a cloud firewall with iptables and OCI security lists for a containerized web service.
- Built a Linux router connecting WAN, LAN and DMZ networks; enabled forwarding and configured SNAT, MASQUERADE and DNAT.
- Configured rule persistence and investigated Docker-generated NAT rules.

## Validation documented in the lab

- Verified routing and firewall behavior.
- Analyzed web, SSH and outbound traffic with tcpdump, Wireshark and IPTraf; checked routes with traceroute.

## Conceptual architecture

```mermaid
flowchart LR
 WAN[WAN] --> R[Linux router / iptables]
 R --> LAN[LAN: containerized web service]
 R --> DMZ[DMZ: web and SSH]
 Internet --> OCI[OCI security list] --> FW[Host firewall] --> WEB[Nginx container]
```

The diagram is a simplified representation, not a live network map. Original configurations, screenshots, credentials and traffic captures are intentionally omitted. This case study is documentation, not a tested deployment package.
