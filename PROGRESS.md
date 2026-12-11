# Learning Progress, Evidence and Revision

**Single source of truth for what has actually been studied and demonstrated.** Update this file after each learning session. Do not mark work complete based on intention or assumed knowledge.

## Learner settings

- Goal: intermediate practical ethical hacking + strong Backend and AI security.
- Current role/background: Python Backend + AI Engineer.
- Time available: 7–10 hours/week.
- Primary environment: Windows 10/11.
- WSL2 Ubuntu: not installed as of the last confirmed check (2026-12-08). Do not assume it has since been installed.
- Learning approach: Understand → Trace → Implement → Test → Document → Revise.
- Teaching pace: one micro-concept per turn; one example; one or two short questions; pause for the learner's response before advancing.
- Roadmap: [ROADMAP.md](ROADMAP.md).
- Master learning instructions: [prompts/master-learning-session-prompt.md](prompts/master-learning-session-prompt.md).
- Reusable generic prompt: [prompts/generic-learning-prompt.md](prompts/generic-learning-prompt.md).
- Chat revision index: [CHAT_INDEX.md](CHAT_INDEX.md) — find the conversation for a concept by its suggested title.

## Current position

**Next learning action:** Continue Stage 0.2 with the remaining CPU and execution concepts, then complete its practical work. Stage 0.1's required Windows/Python process-startup and process-observation activity was completed on 2026-12-10. The optional exact-PID-to-command-line identification was deliberately skipped and is not a blocker.

Why this is next: Stage 0.1's required learning and practical evidence have been recorded. Continue the computer-architecture foundation in roadmap order; this does not erase or invalidate the networking work already done.

**Current habit focus:** Start small, practise instead of replanning, and keep the roadmap frozen for 30 days. A 15-minute session counts.

## Status definitions

- **Not started:** no learning session recorded.
- **Learning:** currently studying; no practical evidence yet.
- **Practiced:** explanation and at least one relevant practical exercise recorded.
- **Revised:** a delayed recall/retest has been completed and scored.
- **Complete:** can independently explain, implement, test, document and recall the concept.

Do not use “Complete” just because a lesson was read or an exercise was attempted.

## Foundational concept tracker

Use this tracker for important concepts that a lesson depends on. It is intentionally selective; do not add every unfamiliar word. A concept moves forward only when the learner demonstrates the corresponding evidence.

**Concept statuses**
- **Not introduced:** not yet explained.
- **Introduced:** explained, but understanding has not yet been demonstrated.
- **Practiced:** used in a relevant exercise.
- **Understood:** explained accurately in the learner's own words, without relying on the lesson text.
- **Needs revision:** previously demonstrated but later recall or application was weak.

| Concept | First relevant lesson | Status | Evidence / next step |
|---|---|---|---|
| Program | 0.1 | Understood | Defined as instructions that tell a computer what to do; explained with a recipe analogy. |
| Source code | 0.1 | Understood | Identified written Python instructions as source code and distinguished them from program output. |
| Executable | 0.1 | Understood | Identified `python.exe` as the executable used to launch the Python interpreter; one interpreter can run multiple Python files. |
| Interpreter | 0.1 | Understood | Explained that the Python interpreter reads/processes source code and executes its instructions. |
| Process | 0.1 | Understood | Distinguished a program from its running instance. |
| PID | 0.1 | Understood | Used `tasklist` and CIM process inspection to observe process IDs. |
| Memory | 0.1 / 0.2 | Understood | Identified RAM as temporary working memory used by a running process; distinguished it from persistent storage. |
| CPU | 0.2 | Understood | Described the CPU as the component that executes instructions; used a worker analogy. |
| Virtual memory | 0.2 | Understood | Explained virtual memory as an OS memory-management mechanism and distinguished it from SSD storage; identified the page file as disk space Windows may use to support virtual memory. |
| Stack | 0.2 | Understood | Explained that the call stack tracks active function calls/frames and follows last-in, first-out order. |
| Heap | 0.2 | Understood | Explained that Python objects such as lists are generally heap-allocated; correctly reasoned that a list can outlive its creating function while a reference remains. |
| Binary | 0.2 | Understood | Converted 1010₂ to 10 and 1101₂ to 13; explained why binary is used to represent digital states. |
| Hexadecimal | 0.2 | Understood | Identified digits 0–9 and A–F; answered A₁₆ = 10, 2F₁₆ = 47 and 10₁₆ = 16, distinguishing hexadecimal from decimal and binary. |
| Bits and bytes | 0.2 | Understood | Recalled 8 bits per byte; correctly calculated 3 bytes = 24 bits and 5 bytes = 40 bits; used decimal KB conversion (5 KB = 5,000 bytes). |
| Network data rates | 0.2 | Understood | Distinguished Mbps (megabits/s) from MB/s (megabytes/s); correctly converted 80 Mbps = 10 MB/s and 40 Mbps = 5 MB/s. |

## Submodule tracker

### Stage 0 — Computer architecture and operating systems

| ID | Subtopic | Status | Learned | Practical work / notes | Next review |
|---|---|---|---|---|---|
| 0.1 | How programs run: executable, process, Python launch | Complete | 2026-12-09 to 2026-12-10 | Required learning and practical activity completed. Explained the relationship between `app.py`, `python.exe` and the interpreter; explained that Windows creates a process to run the interpreter, that the process has its own PID and memory space, and that another process cannot automatically access its in-memory objects. On Windows with Python 3.12.16, started the interpreter, ran `print()`, used `tasklist`, inspected `ProcessId`, `ParentProcessId`, `ExecutablePath` and `CommandLine` with CIM, and observed a parent-child relationship (PIDs 13928 → 35456). On 2026-12-10, ran a Python `input()` call and observed two `python.exe` entries from a second terminal while the program waited. Exact PID-to-command-line mapping was deliberately skipped at the learner's request; it is optional and not a blocker. | D+1 2026-12-10; D+7 2026-12-16; D+30 2027-01-08; D+90 2027-03-09 |
| 0.2 | CPU, RAM, virtual memory and execution | Learning | 2026-12-10 | Conceptual knowledge checks: CPU executes instructions; RAM is fast temporary working memory; virtual memory/page file; stack and heap; Python object references and lifetime; binary and hexadecimal conversions; bits/bytes and decimal storage units; Mbps vs MB/s conversions. No dedicated practical implementation/test has been completed. Remaining roadmap ideas include CPU cores, threads, scheduling, context switching and process isolation. Do not mark complete. | D+1 2026-12-11; D+7 2026-12-17; D+30 2027-01-09; D+90 2027-03-10 |
| 0.3 | OS architecture, kernel, user mode and system calls | Not started | — | | — |
| 0.4 | Linux shell and filesystem | Not started | — | Ubuntu/WSL2 not yet confirmed installed. | — |
| 0.5 | Linux users, permissions, processes, services and logs | Not started | — | | — |
| 0.6 | Windows users, processes, services, permissions and logs | Not started | — | | — |
| 0.7 | Linux/Windows networking and remote access | Not started | — | | — |

### Stage 1 — Networking foundations

| ID | Subtopic | Status | Learned | Practical work / notes | Next review |
|---|---|---|---|---|---|
| 1.1 | Network models | Practiced | 2026-11-30 | OSI 7 layers, simplified TCP/IP 4 layers, encapsulation and layer mapping. Windows: ipconfig, netstat, successful ping to 127.0.0.1; no matching port 8000 output. Optional local HTTP server exercise not performed. | D+1 and D+7 overdue; D+30 2026-12-30; D+90 2027-02-28 |
| 1.2 | Addressing | Practiced | 2026-11-30 | IPv4/IPv6 basics, private/public IP, loopback, MAC/ARP, subnet mask/CIDR, subnet membership and default gateway. Observed private IPv4, 255.255.255.0 (/24), Physical Address and gateway; route print -4 showed default route; arp -a displayed entries; gateway ping succeeded. No IPv6 address observed; this does not prove IPv6 is disabled. | D+1 and D+7 overdue; D+30 2026-12-30; D+90 2027-02-28 |
| 1.3 | Ports and protocols | Practiced | 2026-11-30 | TCP vs UDP, common ports, sockets, listening vs established, loopback vs wildcard binding, TCP states. On 2026-12-01 netstat showed PostgreSQL listening on 0.0.0.0:5432 and [::]:5432; tasklist identified postgres.exe (PID 17032). Observed ESTABLISHED, TIME_WAIT and CLOSE_WAIT. No port 8000 match. Explained conditions required for remote PostgreSQL access. | D+1 and D+7 overdue; D+30 2026-12-30; D+90 2027-02-28 |
| 1.4 | DNS | Not started | — | | — |
| 1.5 | HTTP and HTTPS | Not started | — | | — |
| 1.6 | Routing and network controls | Not started | — | | — |
| 1.7 | Packet analysis | Not started | — | | — |

### Stage 2 — Security foundations and reconnaissance

| ID | Subtopic | Status | Learned | Practical work / notes | Next review |
|---|---|---|---|---|---|
| 2.1 | Security principles, CIA and risk | Not started | — | | — |
| 2.2 | Threat modeling and trust boundaries | Not started | — | | — |
| 2.3 | Identity, access control and cryptography | Not started | — | | — |
| 2.4 | Passwords, secrets and secure sessions | Not started | — | | — |
| 2.5 | Scope, authorization and rules of engagement | Not started | — | | — |
| 2.6 | Reconnaissance, asset discovery and Nmap | Not started | — | | — |
| 2.7 | Vulnerability assessment and reporting | Not started | — | | — |

### Stage 3 — Infrastructure and host security

| ID | Subtopic | Status | Learned | Practical work / notes | Next review |
|---|---|---|---|---|---|
| 3.1 | Linux security and hardening | Not started | — | | — |
| 3.2 | Windows security and hardening | Not started | — | | — |
| 3.3 | Network infrastructure and wireless security | Not started | — | Wireless practice only on owned/authorized equipment. | — |

### Stage 4 — Web application and API penetration testing

| ID | Subtopic | Status | Learned | Practical work / notes | Next review |
|---|---|---|---|---|---|
| 4.1 | Web architecture, HTTP and trust boundaries | Not started | — | | — |
| 4.2 | Broken access control, IDOR and BOLA | Not started | — | | — |
| 4.3 | Injection and SQL injection | Not started | — | | — |
| 4.4 | XSS, CSRF and browser security | Not started | — | | — |
| 4.5 | Authentication, sessions and tokens | Not started | — | | — |
| 4.6 | File handling, path traversal and SSRF | Not started | — | | — |
| 4.7 | API authorization, validation and abuse controls | Not started | — | | — |
| 4.8 | Burp/ZAP workflow, evidence, fixes and retesting | Not started | — | | — |

### Stage 5 — Backend, cloud, containers and DevSecOps

| ID | Subtopic | Status | Learned | Practical work / notes | Next review |
|---|---|---|---|---|---|
| 5.1 | Python/FastAPI secure coding | Not started | — | | — |
| 5.2 | PostgreSQL, Redis, queues and tenant isolation | Not started | — | | — |
| 5.3 | Docker and container security | Not started | — | | — |
| 5.4 | AWS IAM, VPC, EC2, S3 and RDS security | Not started | — | | — |
| 5.5 | ECS/Fargate, ECR, secrets, KMS and audit | Not started | — | | — |
| 5.6 | CI/CD, dependency and IaC security | Not started | — | | — |

### Stage 6 — AI, LLM and RAG security

| ID | Subtopic | Status | Learned | Practical work / notes | Next review |
|---|---|---|---|---|---|
| 6.1 | LLM/RAG architecture and attack surface | Not started | — | | — |
| 6.2 | Prompt injection and sensitive information disclosure | Not started | — | | — |
| 6.3 | RAG document poisoning and retrieval manipulation | Not started | — | | — |
| 6.4 | Vector database access control and tenant isolation | Not started | — | | — |
| 6.5 | Agent/tool security and excessive agency | Not started | — | | — |
| 6.6 | AI red teaming, evaluation and monitoring | Not started | — | | — |

### Stage 7 — Professional assessment and capstone

| ID | Subtopic | Status | Learned | Practical work / notes | Next review |
|---|---|---|---|---|---|
| 7.1 | Web application assessment | Not started | — | | — |
| 7.2 | API assessment | Not started | — | | — |
| 7.3 | Cloud/container review | Not started | — | | — |
| 7.4 | RAG/LLM security assessment | Not started | — | | — |
| 7.5 | Professional report, remediation and retest | Not started | — | | — |
| 7.6 | Sanitized portfolio | Not started | — | | — |

## Learning log

Record actual sessions only. A short entry is enough.

| Date | Subtopic | What I understood | What I implemented/tested | Result, difficulty and next action |
|---|---|---|---|---|
| 2026-11-30 | 1.1 Network models | OSI and simplified TCP/IP models, encapsulation, IP vs MAC vs ports, TCP vs UDP, DNS and ICMP concepts; connected the layers to FastAPI, PostgreSQL and external LLM connectivity. | Ran ipconfig; inspected netstat; pinged 127.0.0.1; checked port 8000. | Practiced. Local HTTP server/curl exercise not performed. |
| 2026-11-30 | 1.2 Addressing | IPv4/IPv6 basics, private/public IP, loopback, MAC/ARP, subnet masks/CIDR, same vs different subnet and default gateway. | Observed private IPv4, 255.255.255.0 (/24), Wi-Fi Physical Address and gateway; route print -4, arp -a and gateway ping. | Practiced. No IPv6 address observed in output; no claim that IPv6 is disabled. |
| 2026-12-01 | 1.3 Ports and protocols | TCP vs UDP, ports, sockets, listening vs established, wildcard vs loopback binding and TCP states. | netstat -ano -p tcp; inspected port 5432; tasklist identified postgres.exe PID 17032; observed 0.0.0.0:5432 and [::]:5432 plus ESTABLISHED, TIME_WAIT and CLOSE_WAIT. | Practiced. Dedicated client-server connection exercise not performed. |
| 2026-12-09 | 0.1 | Program, source code, executable, interpreter, process, PID and RAM; distinguished program vs process and explained parent-child process relationship. | Checked Python 3.12.16; started interactive Python; executed `print("Hello from my Python process")`; used `tasklist /FI "IMAGENAME eq python.exe"`; inspected Python processes with `Get-CimInstance Win32_Process` and `Format-List` to view PID, parent PID, executable path and command line. | Vocabulary checks answered correctly. Observed two Python processes and parent PID 13928 → child PID 35456. Exact mapping of either PID to the interactive REPL was not confirmed. Continue Stage 0.1 with a fuller startup/lifecycle trace. |
| 2026-12-10 | 0.1 | Completed the required Windows/Python startup and process-observation activity. Explained that `python.exe` runs `app.py` through the interpreter, Windows creates a process with its own PID and memory space, and separate processes cannot automatically access each other's objects. | Started `python -c "input('Python is waiting. Press Enter to exit...')"` in one Git Bash terminal; while it waited, ran `tasklist | grep -i python` in a second terminal. Earlier that day, used `tasklist` and PowerShell CIM to inspect Python process IDs, parent PID, executable path and command line. | Observed Python processes, including two entries (PIDs 7536 and 9272) while the input call waited, and a parent-child relationship in the earlier session (13928 → 35456). Exact PID-to-command mapping was deliberately skipped as optional. No process was terminated or modified. Stage 0.1 required activity completed. |
| 2026-12-10 | 0.2 | Understood CPU as the instruction-executing component; RAM vs storage; virtual memory/page file; stack vs heap and object lifetime; binary and hexadecimal; bits/bytes; Mbps vs MB/s. | Answered short conceptual and arithmetic knowledge checks, including binary/hex conversions and data-rate conversions. | Conceptual learning only; no dedicated practical implementation or system inspection for 0.2 yet. Continue with the remaining 0.2 ideas and practical work when appropriate. |

## Practical evidence register

Keep evidence sanitized. Do not record real IP/MAC values, credentials, tokens, private keys, customer data or sensitive production details.

| Date | Authorized scope | Evidence / skill demonstrated | Result / limitation |
|---|---|---|---|
| 2026-11-30 | Own Windows machine; local networking and loopback | ipconfig configuration, netstat connection states, successful ping to 127.0.0.1, no matching port 8000 output; explained OSI/TCP-IP layers. | Observations completed. Local HTTP server/curl test not performed. |
| 2026-11-30 | Own Windows machine; local adapter and gateway | Private IPv4 range, /24 subnet mask, Wi-Fi Physical Address and default gateway; route print -4 default route; arp -a entries; gateway ping; CIDR and subnet reasoning. | Completed. Actual addresses/MAC values intentionally not recorded. No IPv6 address observed; does not mean IPv6 is disabled. |
| 2026-12-01 | Own Windows machine; passive local TCP inspection | PostgreSQL listening on 0.0.0.0:5432 and [::]:5432; postgres.exe PID 17032; observed listening, established, TIME_WAIT and CLOSE_WAIT states. | Inspection and knowledge check completed. No remote connection attempt or firewall/service configuration change. |
| 2026-12-09 | Own Windows machine; Python process inspection | Started Python 3.12.16 interactive interpreter, executed a print instruction, listed `python.exe` processes and inspected PID, parent PID, executable path and command line. | Observed two Python processes and parent-child relationship PID 13928 → PID 35456. Exact PID of the interactive REPL was not independently established; no process was terminated or modified. |
| 2026-12-10 | Own Windows machine; local Python process observation | Started a Python command waiting at `input()` and observed `python.exe` entries with `tasklist | grep -i python` from a second Git Bash terminal. | Two Python processes were listed (PIDs 7536 and 9272). Exact mapping to the waiting command was not checked by learner choice; no process was changed or stopped. |

## Spaced revision tracker

Schedule from the first learned date. Reviews marked pending are not completed until the learner attempts them and records a score.

| Subtopic | Learned date | D+1 review | D+7 review | D+30 review | D+90 review |
|---|---|---|---|---|---|
| 1.1 Network models | 2026-11-30 | 2026-12-01 — Pending/overdue | 2026-12-07 — Pending/overdue | 2026-12-30 — Pending | 2027-02-28 — Pending |
| 1.2 Addressing | 2026-11-30 | 2026-12-01 — Pending/overdue | 2026-12-07 — Pending/overdue | 2026-12-30 — Pending | 2027-02-28 — Pending |
| 1.3 Ports and protocols | 2026-11-30 | 2026-12-01 — Pending/overdue | 2026-12-07 — Pending/overdue | 2026-12-30 — Pending | 2027-02-28 — Pending |
| 0.1 Programs and processes | 2026-12-09 | 2026-12-10 — Pending | 2026-12-16 — Pending | 2027-01-08 — Pending | 2027-03-09 — Pending |
| 0.2 CPU, memory and execution | 2026-12-10 | 2026-12-11 — Pending | 2026-12-17 — Pending | 2027-01-09 — Pending | 2027-03-10 — Pending |

**Revision method**
- D+1: explain the key ideas without notes and answer three questions.
- D+7: redraw the flow and repeat a small practical exercise.
- D+30: solve a new scenario or troubleshoot a related problem.
- D+90: connect the concept to an engineering/security task and explain it independently.

**Score scale:** 0 = could not recall; 1 = needed notes/help; 2 = mostly recalled; 3 = explained and implemented independently. Record score and date after attempting the review. If score is 0 or 1, revisit the concept and schedule another short review.

## Session backlog

Keep distractions and new ideas here instead of switching topics mid-session.

- [ ] Confirm/install WSL2 Ubuntu when the OS learning path requires it.
- [ ] Complete optional local HTTP server/curl exercise for networking.
- [ ] Complete a dedicated local client-server connection exercise for ports/protocols.
- [ ] Revisit overdue networking reviews during their next suitable revision session.

## Session note template

Copy this after a learning session:

**Date / subtopic:**  
**What I can explain without notes:**  
**What I implemented:**  
**What I tested and expected vs actual result:**  
**What confused me:**  
**Backend + AI connection:**  
**Evidence (sanitized):**  
**Revision due:**  
**Next small action:**
