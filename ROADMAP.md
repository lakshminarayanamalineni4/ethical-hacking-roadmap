# Ethical Hacking + Backend & AI Security Roadmap

**Source of truth for what to learn.** This roadmap is designed for an intermediate Backend + AI Engineer who wants practical, intermediate-level ethical hacking skills and the ability to build and secure production-oriented backend and AI systems.

## Your learning target

By the end, aim to be able to:
- Explain how computers, operating systems, networks, web applications and cloud systems work.
- Assess owned systems and explicitly authorized labs methodically.
- Find, validate and explain vulnerabilities without causing harm.
- Recommend fixes and verify them with repeatable tests.
- Secure Python/FastAPI, PostgreSQL, Docker, AWS, APIs, RAG pipelines, vector databases, LLM applications and agents.
- Produce clear, evidence-based security assessment reports.

**Time:** 7–10 hours/week.  
**Target:** Intermediate practical penetration-testing ability.  
**Environment:** Windows 10/11; add WSL2 Ubuntu when ready. Kali, Docker and isolated VMs are introduced when useful—not all at once.  
**Duration:** No fixed deadline. Progress is based on demonstrated ability, not weeks elapsed.

## How to use this roadmap

1. Open [PROGRESS.md](PROGRESS.md) to see the current position and today's next action.
2. Follow the stages below in order. One manageable subtopic at a time.
3. Use the learning cycle for every subtopic.
4. Record only real work and evidence in PROGRESS.md.
5. Keep the roadmap stable for 30 days. Put interesting new topics in a backlog instead of changing the plan mid-session.

## Incremental teaching method

Use a strict **one-small-step-at-a-time** teaching pace throughout every stage—not only for foundational vocabulary:
1. Teach exactly one small idea or closely related micro-concept.
2. Give one familiar analogy or concrete example. Use a Backend + AI example when it genuinely helps.
3. Ask one or two short questions, or give one tiny exercise.
4. Stop and wait for the learner's response. Do not continue to the next idea in the same turn.
5. Evaluate the response, correct misunderstandings and explain differently or use a smaller example when needed.
6. Move forward only after addressing the learner's response. Keep practical work similarly incremental.

Do not explain an entire subtopic, introduce several new concepts, or provide a long list of tasks at once. Avoid unexplained technical terms: introduce prerequisites before relying on them. The learner may ask for another explanation or example at any point. A short focused session is better than an overwhelming lesson.

## The learning cycle

For every subtopic, follow:

1. **Understand** — what it is, why it exists and how it works.
2. **Trace** — follow the process, request or data flow; identify identities, permissions and trust boundaries.
3. **Implement** — perform a small, reproducible exercise in your own environment or an authorized lab.
4. **Test** — check expected, invalid, unauthorized, boundary and failure cases.
5. **Document** — record what you did, what happened, what it means and how to fix issues.
6. **Revise** — recall without notes and repeat a small exercise after 1, 7, 30 and 90 days.

A topic is not complete just because it was read or watched. Completion means you can explain it, perform a relevant exercise, interpret the result, test it and recall it later.

## Vocabulary-first teaching standard

Before teaching a lesson, identify the technical terms and prerequisite ideas it depends on. Do not assume that general programming experience means the learner knows operating-system, networking, security or infrastructure vocabulary.

For each unfamiliar foundational term:
- Give a plain-language definition before relying on the term.
- Explain why the concept exists and what problem it solves.
- Give a familiar analogy, then a technically accurate example.
- Contrast it with commonly confused terms where useful.
- Connect it to a Backend + AI example when relevant.
- Ask a short recall question to check understanding.

Introduce only a manageable group of related terms at a time. If a new term becomes necessary during an explanation, command, diagram or lab, pause and explain it before continuing. Do not turn lessons into huge glossary dumps or require memorization of every word. Track important foundational concepts in PROGRESS.md using: **Not introduced**, **Introduced**, **Practiced**, **Understood**, and **Needs revision**. These concept statuses are separate from subtopic completion: exposure is not understanding, and a practical exercise is not proof of independent recall.

## Command literacy and safe execution — mandatory for every practical lesson

Never ask the learner to run a command blindly or imply that memorizing commands is the goal. Before each new command (including PowerShell, Linux, Python, Git, Docker, cloud CLI and security tools):
1. **Purpose:** explain in plain language what question the command answers or what task it performs, and why it is needed now.
2. **Breakdown:** explain the command name, important arguments/options, paths, pipes, filters, variables and unfamiliar symbols/operators. Explain only the meaningful parts needed at this stage; do not overwhelm the learner with a full shell-language lecture.
3. **Expected result:** show a representative/sanitized example of the output and explain what to look for. Clearly distinguish example output from the learner's actual result.
4. **Impact and safety:** classify it as read-only, state-changing, installation/configuration, network/security testing, or potentially destructive. Explain what it reads, creates, changes, sends or stops; identify the target/scope and likely side effects. Prefer read-only and reversible steps first.
5. **Execution:** give one small command or command group at a time, wait for the learner's result, then interpret it before proceeding. Do not chain commands in ways that hide intermediate results.
6. **Verification/undo:** for any change, explain how to verify it and how to reverse it when practical. Get explicit confirmation before consequential changes; do not run destructive or disruptive actions as routine exercises.

A learner may safely execute a well-scoped read-only command after its purpose, key parts, expected output and privacy implications have been explained; they do not need to master every syntax detail first. However, never say “just run this” without explanation. Explain commands that expose process command lines, environment variables, network details or logs may reveal secrets or personal information; ask the learner to redact sensitive output before sharing. Use placeholders for identifiers and paths, and tell the learner exactly what to replace. If a command's effect or target is uncertain, stop and clarify rather than guess.

Build command fluency gradually: first explain and guide; later ask the learner to predict output and modify safe parameters; eventually let them choose and justify commands independently. Assess understanding of what a command does and how to interpret its result—not rote memorization.

## Stage 0 — Computer architecture and operating systems

**Purpose:** Understand the machine that runs your applications and the operating-system mechanisms that security controls rely on.

### 0.1 How programs run
- Prerequisite vocabulary: program, source code, executable, interpreter, command, process, PID and memory.
- Source code vs executable/interpreter.
- How Windows locates and launches an executable.
- Process creation, process IDs and process lifecycle.
- CPU instructions, RAM, storage and loading a program.
- What happens when you run `python app.py`.

### 0.2 CPU, memory and execution
- CPU cores, processes, threads and scheduling.
- RAM, virtual memory, stack and heap at a conceptual level.
- Context switching and why processes are isolated.
- Basic binary and hexadecimal literacy.

### 0.3 Operating-system architecture
- Kernel vs user space and system calls.
- Privileged vs unprivileged execution.
- Drivers, services, interrupts and boot sequence.
- Filesystems and file metadata.

### 0.4 Linux foundations
- Ubuntu/WSL2 setup and terminal basics.
- Filesystem navigation, pipes, redirection and text tools.
- Users, groups, sudo, ownership and rwx permissions.
- Processes, signals, services, packages, environment variables and logs.
- SSH basics and safe shell scripting.

### 0.5 Windows foundations
- Windows processes, services and users/groups.
- NTFS permissions and UAC concepts.
- PowerShell fundamentals, Event Viewer and Windows logs.
- Windows Defender Firewall and basic host security.
- Registry concepts and Active Directory fundamentals.

**Practical outcome:** Inspect processes, services, memory/resource use, permissions and logs on Windows and Linux. Explain how a Python application starts and what operating-system resources it uses.

**Engineering connection:** Debug a local FastAPI process, identify which user runs it, inspect its listening sockets and logs, and understand why running services with unnecessary privileges is risky.

## Stage 1 — Networking foundations

**Purpose:** Understand how systems find each other and exchange data. Your existing 1.1–1.3 work is retained in PROGRESS.md.

### 1.1 Network models
- OSI 7-layer model and TCP/IP model.
- Encapsulation/decapsulation and client/server communication.
- LAN, WAN, network interfaces and common network devices.

### 1.2 Addressing
- IPv4 and IPv6; public, private and loopback addresses.
- MAC addresses, ARP, subnet masks and CIDR.
- Same-subnet communication, default gateways and routing basics.
- DHCP, NAT and DNS relationship.

### 1.3 Ports and protocols
- TCP vs UDP; ports, sockets and common services.
- Listening vs established connections; TCP states.
- Loopback binding vs wildcard binding; exposure implications.

### 1.4 DNS
- Resolver, recursive lookup, caching and TTL.
- A, AAAA, CNAME, MX, TXT and NS records.
- DNS troubleshooting and common misconfigurations.

### 1.5 HTTP and HTTPS
- Request/response, methods, status codes and headers.
- Cookies, sessions, redirects and content types.
- TLS, certificates, HTTPS and basic browser security.

### 1.6 Routing and network controls
- Routing tables, NAT, firewalls and segmentation.
- VPNs, proxies and reverse proxies.
- Cloud security groups and network ACL concepts.

### 1.7 Packet analysis
- Wireshark basics and display filters.
- DNS lookup, TCP handshake and HTTP request flow.
- What TLS encrypts and what a packet capture can/cannot reveal.
- Ethical capture scope and privacy.

**Practical outcome:** Trace a local browser/API request to a local service, inspect DNS and TCP behavior, and explain where routing or firewall controls apply.

**Engineering connection:** Trace client → reverse proxy → FastAPI → PostgreSQL/Redis → external AI provider. Identify each hostname, port, protocol and trust boundary.

## Stage 2 — Security foundations and reconnaissance

**Purpose:** Learn how to reason about risk and plan safe assessments before using offensive tools.

### 2.1 Security principles
- Confidentiality, integrity and availability.
- Assets, threats, vulnerabilities, exploits, likelihood, impact and risk.
- Least privilege, defense in depth and secure defaults.

### 2.2 Threat modeling
- Data-flow diagrams and trust boundaries.
- Attacker goals, abuse cases and STRIDE as a thinking aid.
- Threat modeling a login, API and RAG workflow.

### 2.3 Identity and cryptography
- Authentication vs authorization; MFA and access control.
- RBAC, ABAC, service identities and least privilege.
- Encoding vs encryption vs hashing.
- Symmetric/asymmetric encryption, TLS, certificates and key management.
- Password hashing (Argon2id/bcrypt), salts and secret storage.

### 2.4 Reconnaissance and assessment planning
- Written authorization, scope, exclusions, time windows and stop conditions.
- Passive vs active reconnaissance.
- Asset discovery, DNS information and service enumeration.
- Nmap fundamentals, port states, service identification and limitations.
- CVE/CVSS, false positives and vulnerability validation.
- Evidence quality and responsible reporting.

**Practical outcome:** Write a scope statement for a local lab, inventory its services, interpret scan output and distinguish a verified issue from an unverified scanner result.

## Stage 3 — Infrastructure and host security

**Purpose:** Understand how hosts are configured, attacked and hardened.

### 3.1 Linux security
- Users, groups, sudo and file permissions.
- Processes, services, scheduled jobs and logs.
- SSH configuration, firewall basics and patching.
- Common misconfiguration and privilege-escalation concepts.
- SUID/SGID, capabilities and service permissions in intentionally vulnerable labs.

### 3.2 Windows security
- Local users/groups, UAC, services and process privileges.
- NTFS permissions, PowerShell and event logs.
- Defender Firewall, patching and secure remote access.
- Active Directory, domain identity and Kerberos fundamentals.
- Common misconfiguration concepts in isolated labs.

### 3.3 Network and wireless security
- Network segmentation and management interfaces.
- Secure router administration and firmware updates.
- WPA2/WPA3, guest networks and wireless encryption concepts.
- Rogue access point and weak configuration risks—study and test only on equipment/network you own or are authorized to assess.
- VPN and remote-access security.

**Practical outcome:** Review and harden a disposable Linux/Windows lab host and your own router configuration; document before/after evidence.

## Stage 4 — Web application and API penetration testing

**Purpose:** Build the ability to assess common web and API vulnerabilities and fix them in code.

### 4.1 Web fundamentals
- Browser/client/server architecture, reverse proxies and trust boundaries.
- Same-origin policy, CORS, cookies, sessions and TLS.
- Burp Suite Community, browser devtools and OWASP ZAP.

### 4.2 Core web vulnerabilities
- Broken access control, IDOR and BOLA.
- SQL injection and other injection classes.
- Cross-site scripting (stored, reflected and DOM).
- CSRF and browser security controls.
- Path traversal and insecure file uploads.
- SSRF, insecure configuration and information disclosure.
- Authentication/session weaknesses and rate-limit failures.

### 4.3 API security
- REST design, methods, schemas and OpenAPI.
- Authentication: sessions, JWT, OAuth2/OIDC concepts.
- Authorization: object-level, function-level and tenant-level checks.
- BOLA/IDOR, mass assignment and excessive data exposure.
- Input/output validation, error handling and pagination limits.
- Rate limiting, quotas, request-size limits, timeouts and replay considerations.
- Webhooks and GraphQL security basics.
- OWASP Top 10 and OWASP API Security Top 10.

### 4.4 Practical assessment workflow
- Map routes and roles.
- Build a role/tenant authorization matrix.
- Test positive, negative and cross-user access.
- Reproduce issues only in a local intentionally vulnerable lab.
- Capture evidence, implement a fix and add regression tests.

**Practical outcome:** Assess a local training app and a deliberately vulnerable FastAPI API. Demonstrate and fix selected vulnerabilities, including an object-level authorization issue.

## Stage 5 — Secure Backend, cloud, containers and DevSecOps

**Purpose:** Apply security directly to your engineering stack and deployment workflows.

### 5.1 Python and FastAPI
- Secure validation, authentication and authorization.
- Dependency and configuration security.
- SQL injection prevention, safe error handling and logging.
- CORS, security headers, rate limits and request limits.
- File upload and download controls.
- Security testing and dependency scanning.

### 5.2 Databases and supporting services
- PostgreSQL roles, grants, least privilege and connection security.
- SQLAlchemy safe query patterns and migrations.
- Redis, queues and cache security.
- Encryption, backups, auditing and data retention.
- Multi-tenant isolation and access-control enforcement.

### 5.3 Docker and container security
- Images, layers, registries, namespaces and cgroups.
- Non-root containers, capabilities and read-only filesystems.
- Secrets, mounts, exposed ports and minimal images.
- Image scanning and container runtime basics.
- Kubernetes security fundamentals where relevant.

### 5.4 AWS security
- Shared responsibility and account security.
- IAM users, roles, policies, trust policies and MFA.
- VPC, public/private subnets, route tables, security groups and NACLs.
- EC2, S3, RDS, ECS/Fargate and ECR security basics.
- Secrets Manager, KMS and encryption.
- CloudTrail, CloudWatch, monitoring and incident evidence.

### 5.5 DevSecOps
- Dependency, SAST, DAST, container and IaC scanning.
- Secret detection and secure CI/CD.
- Software supply-chain risks and artifact provenance.
- Security regression tests, logging and incident response.

**Practical outcome:** Harden a local containerized FastAPI/PostgreSQL deployment and review a small test AWS environment without exposing public resources unintentionally.

## Stage 6 — AI, LLM and RAG security

**Purpose:** Secure AI applications beyond ordinary web security.

### 6.1 AI application attack surface
- LLM request flow, prompts, context, tools and outputs.
- RAG ingestion, chunking, embeddings, retrieval and vector stores.
- Agents, function calling and external integrations.

### 6.2 LLM risks
- Direct and indirect prompt injection.
- Sensitive information disclosure and system-prompt exposure.
- Insecure output handling and unsafe generated content.
- Denial of service and unbounded resource consumption.
- Excessive agency, unsafe tool/plugin use and supply-chain risks.
- OWASP Top 10 for LLM applications.

### 6.3 RAG and vector database security
- Malicious document ingestion and document poisoning.
- Retrieval manipulation and untrusted retrieved instructions.
- Document-level ACLs and tenant isolation.
- Metadata filtering, embedding access and deletion lifecycle.
- Cross-user/cross-tenant data leakage tests.

### 6.4 Agent and tool security
- Tool allowlists and least-privilege permissions.
- Server-side authorization independent of model decisions.
- Input validation, output validation and sandboxing.
- Human approval for sensitive actions.
- Audit logs and safe failure behavior.

### 6.5 AI red teaming and evaluation
- Build safe test cases for prompt injection and data leakage.
- Test RAG authorization and retrieval boundaries.
- Test tool permission boundaries and refusal behavior.
- Understand guardrail limitations; measure and monitor behavior.

**Practical outcome:** Threat-model and test a local RAG application for prompt injection, document access-control failures, cross-tenant retrieval and unsafe tool actions.

## Stage 7 — Professional assessment and capstone

**Purpose:** Combine the skills into a repeatable, professional assessment process.

- Confirm authorization, scope, exclusions and rules of engagement.
- Plan reconnaissance and map the attack surface.
- Enumerate and validate vulnerabilities in the approved lab.
- Demonstrate impact safely and stop at agreed boundaries.
- Record reproducible, sanitized evidence.
- Rate severity with a reasoned methodology.
- Explain root cause, business impact and remediation.
- Retest fixes and document limitations.

**Portfolio deliverables:**
1. Local web application assessment report.
2. FastAPI API security test suite and remediation notes.
3. Docker/AWS configuration review.
4. RAG/LLM security assessment with safe test cases.
5. A reusable security checklist for engineering design and pull requests.

## Recommended lab/tool progression

Do not install everything at once. Introduce tools only when the current lesson needs them.

- **Start:** Windows PowerShell, Task Manager, built-in networking commands.
- **Operating systems:** WSL2 Ubuntu; use a disposable VM when isolation is needed.
- **Networking:** Wireshark and Nmap, initially against localhost/owned lab targets.
- **Web/API:** OWASP Juice Shop, Burp Suite Community or OWASP ZAP, Postman and a local FastAPI app.
- **Infrastructure:** Docker and intentionally vulnerable training VMs on isolated networks.
- **Cloud:** Dedicated test AWS account/environment with MFA, budget alerts and no unintended public exposure.
- **AI security:** Local demo RAG app, synthetic documents and test accounts.

## Study rhythm and consistency rules

With 7–10 hours/week, use a flexible target:
- 2–3 hours: understand and trace concepts.
- 3–4 hours: practical labs and testing.
- 1 hour: apply the learning to Backend + AI engineering.
- 1 hour: revision.
- 30 minutes: documentation.

Keep the plan simple:
- Minimum session: 15 minutes. Normal session: 45–60 minutes.
- One concept or practical task per session.
- Aim for 80% doing and 20% planning.
- Freeze the roadmap for 30 days; put new ideas in a backlog.
- Never miss twice. If you miss a day, resume—do not compensate with an oversized session.
- Do not wait for perfect understanding. Learn enough to attempt the exercise, then deepen understanding through testing.
- Measure practical outcomes, not hours watched or tools installed.

## Safety and ethics

Only test systems you own or have explicit written authorization to assess. Use localhost, isolated VMs/containers and intentionally vulnerable training apps. Confirm scope and stop conditions before testing. Do not scan or exploit public systems, employer infrastructure or third-party assets without written permission. Avoid destructive tests, service disruption and data exfiltration. Use synthetic data and never store credentials, tokens, private keys, customer data or sensitive logs in this repository.

## Completion standard

A stage is complete when its subtopics have:
- An explanation in your own words.
- A traced flow or diagram where appropriate.
- A repeatable authorized practical exercise.
- Tests and interpreted results.
- A secure remediation or defensive recommendation where relevant.
- Sanitized evidence in PROGRESS.md.
- Successful delayed revision.

The roadmap is a guide, not a deadline. Move forward based on demonstrated skill.
