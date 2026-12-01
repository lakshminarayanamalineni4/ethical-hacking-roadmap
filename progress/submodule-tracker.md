# Submodule progress tracker

Use one status consistently: **Not started → Learning → Practiced → Revised → Complete**.

Complete means you can explain, implement, test and revise the concept—not merely that you watched a video.

| ID | Submodule | Status | Learned date | Implemented date | Next review | Evidence / notes |
|---|---|---|---|---|---|---|
| 1.1 | Network models | Practiced | 2026-11-30 | 2026-11-30 | 2026-12-01 | OSI 7 layers, simplified TCP/IP 4 layers, encapsulation and mapping; observed ipconfig, netstat and loopback ping. Local HTTP server exercise optional/not performed. See learning log and evidence register. |
| 1.2 | Addressing | Practiced | 2026-11-30 | 2026-11-30 | 2026-12-01 | Covered IPv4/IPv6 basics, private/public IP, loopback, MAC/ARP, subnet mask/CIDR, same vs different subnets, default gateway. Observed ipconfig; identified private IPv4 and 255.255.255.0 (/24); found Physical Address and gateway; route print -4 showed default route; arp -a displayed entries; gateway ping successful. See learning log and evidence register. |
| 1.3 | Ports and protocols | Practiced | 2026-11-30 | 2026-12-01 | 2026-12-01 | Learned TCP vs UDP, port numbers, common service ports, listening sockets, loopback vs wildcard binding, and TCP connection states. Windows netstat showed PostgreSQL listening on 0.0.0.0:5432 and [::]:5432; tasklist identified postgres.exe (PID 17032). Inspected listening, established, TIME_WAIT and CLOSE_WAIT entries. No matching port 8000 entry found. Explained network exposure requirements. See learning log and evidence register. |
| 1.4 | DNS | Not started | | | | |
| 1.5 | HTTP and HTTPS | Not started | | | | |
| 1.6 | Routing and network controls | Not started | | | | |
| 1.7 | Packet analysis | Not started | | | | |
| 2.1 | Linux shell | Not started | | | | |
| 2.2 | Users and permissions | Not started | | | | |
| 2.3 | Processes and services | Not started | | | | |
| 2.4 | Logs and troubleshooting | Not started | | | | |
| 2.5 | Windows security basics | Not started | | | | |
| 2.6 | Shell automation | Not started | | | | |
| 3.1 | CIA triad and risk | Not started | | | | |
| 3.2 | Threat modeling | Not started | | | | |
| 3.3 | Identity and access | Not started | | | | |
| 3.4 | Cryptography | Not started | | | | |
| 3.5 | Password and secret storage | Not started | | | | |
| 3.6 | Sessions and tokens | Not started | | | | |
| 3.7 | Secure error handling | Not started | | | | |
| 4.1 | Scope and rules of engagement | Not started | | | | |
| 4.2 | Asset discovery | Not started | | | | |
| 4.3 | Port scanning | Not started | | | | |
| 4.4 | Service identification | Not started | | | | |
| 4.5 | Vulnerability assessment | Not started | | | | |
| 4.6 | Evidence and reporting | Not started | | | | |
| 5.1 | Web architecture and trust boundaries | Not started | | | | |
| 5.2 | Broken access control | Not started | | | | |
| 5.3 | Injection and SQL injection | Not started | | | | |
| 5.4 | Cross-site scripting | Not started | | | | |
| 5.5 | CSRF and browser controls | Not started | | | | |
| 5.6 | Authentication and sessions | Not started | | | | |
| 5.7 | Path traversal and file handling | Not started | | | | |
| 5.8 | SSRF and security configuration | Not started | | | | |
| 5.9 | Security testing workflow | Not started | | | | |
| 6.1 | API design and attack surface | Not started | | | | |
| 6.2 | Authentication | Not started | | | | |
| 6.3 | Authorization | Not started | | | | |
| 6.4 | Input and output validation | Not started | | | | |
| 6.5 | Abuse controls | Not started | | | | |
| 6.6 | API data protection | Not started | | | | |
| 6.7 | API testing | Not started | | | | |
| 7.1 | Network architecture review | Not started | | | | |
| 7.2 | Service and configuration review | Not started | | | | |
| 7.3 | Vulnerability validation | Not started | | | | |
| 7.4 | Controlled exploitation concepts | Not started | | | | |
| 7.5 | Windows/Linux hardening | Not started | | | | |
| 7.6 | Assessment report | Not started | | | | |
| 8.1 | AWS shared responsibility | Not started | | | | |
| 8.2 | IAM | Not started | | | | |
| 8.3 | VPC and network controls | Not started | | | | |
| 8.4 | Storage and data protection | Not started | | | | |
| 8.5 | Monitoring and audit | Not started | | | | |
| 8.6 | Docker security | Not started | | | | |
| 8.7 | CI/CD and dependencies | Not started | | | | |
| 9.1 | Web app assessment | Not started | | | | |
| 9.2 | API assessment | Not started | | | | |
| 9.3 | Cloud/container review | Not started | | | | |
| 9.4 | Professional reporting | Not started | | | | |
| 9.5 | Portfolio hygiene | Not started | | | | |

## Self-rating
0 = cannot recall; 1 = needed notes/help; 2 = mostly recalled; 3 = explained and implemented independently. Aim for 2–3.

Update the row whenever you study or revise a submodule. Link to sanitized lab notes, tests, screenshots or commits.
