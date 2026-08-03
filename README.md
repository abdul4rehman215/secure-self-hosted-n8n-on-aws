<p align="center">
  <img src="assets/branding/repository-banner.png" alt="Secure self-hosted n8n on AWS — cloud infrastructure, security and workflow automation" width="100%">
</p>

# Engineering a Secure Self-Hosted n8n Platform on AWS

A production-tested n8n delivery approach combining cloud infrastructure, security engineering and workflow automation.

This project covers the work around the workflow engine—not only the workflow itself: AWS infrastructure, controlled ingress, DNS, trusted HTTPS, reverse proxying, request inspection, OAuth integration, runtime resilience, validation and operational handover.

<p>
  <a href="case-study/Secure_Self_Hosted_n8n_on_AWS_Case_Study.pdf"><strong>Read the full case study</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/abdul4rehman215/"><strong>Connect on LinkedIn</strong></a>
</p>

---

## Results at a glance

<p align="center">
  <img src="assets/results/validation-results.png" alt="Validation results: 32 checks passed, HTTP 200 readiness, 917 CRS rules, four safe detections, private n8n listener and healthy runtime" width="100%">
</p>

| Result | What it shows |
|---|---|
| **32 / 32 checks passed** | Host, runtime, persistence, listeners, Nginx, DNS, TLS, WAF mode, OAuth and readiness were assessed with no warnings or failures. |
| **HTTP 200 readiness** | The application responded successfully both directly on the host and through the public HTTPS path. |
| **127.0.0.1:5678 only** | n8n was not exposed as a public application listener. |
| **917 CRS rules loaded** | ModSecurity and OWASP CRS were attached to HTTPS traffic. |
| **4 safe-test detections** | A controlled XSS-pattern test produced usable audit evidence without interrupting n8n. |
| **Healthy runtime** | The validated state showed `OOMKilled=false`, `ExitCode=0` and `RestartCount=0`. |

---

## Why this project matters

n8n can be installed quickly. A business-ready deployment needs more than a running container because the platform handles API credentials, webhook traffic and business automation.

| Business or operational risk | Engineering response |
|---|---|
| Direct public application exposure | Nginx is the public edge; n8n listens only on the EC2 loopback interface. |
| Unencrypted browser and webhook traffic | A browser-trusted certificate enables HTTPS and HTTP-to-HTTPS redirection. |
| Suspicious web requests | ModSecurity and OWASP CRS inspect and log application-layer attack patterns. |
| OAuth callback failures | Google Cloud and n8n use the same exact HTTPS redirect URI, with larger Nginx request buffers. |
| Memory-driven interruption | Capacity was corrected after OOM troubleshooting, with swap added as a resilience layer. |
| One-off manual delivery | The implementation was converted into reusable deployment and operations playbooks. |

**The goal is simple:** build useful automation on infrastructure that is controlled, testable and recoverable.

---

## What I delivered

- A dedicated AWS-hosted n8n environment
- Controlled public ingress through Nginx
- Private n8n application exposure on `127.0.0.1:5678`
- Custom DNS and a trusted Let’s Encrypt certificate
- WebSocket and long-running workflow support
- ModSecurity with OWASP CRS detection and audit logging
- Google OAuth and Google Sheets API integration
- Persistent n8n application state
- AWS Systems Manager administration
- Read-only health and security validation
- Reusable deployment, recovery and operations procedures

---

## Architecture

<p align="center">
  <img src="assets/architecture/secure-n8n-architecture.png" alt="Users and webhooks pass through DNS, an AWS security group, Nginx, TLS and OWASP CRS before reaching private Dockerized n8n" width="100%">
</p>

The live request path is deliberately easy to audit:

```text
Users / webhooks → Public DNS → AWS security group → Nginx + TLS
→ ModSecurity + OWASP CRS → 127.0.0.1:5678 → Dockerized n8n
```

Administrative access follows a separate path through AWS Systems Manager.

> **Accuracy boundary:** the live case-study instance used persistent SQLite state. The reusable client baseline extends the design with PostgreSQL, monitoring, backup, isolated restore and controlled WAF promotion.

[Read the architecture decisions →](ARCHITECTURE.md)

---

## Evidence from the live deployment

### AWS foundation and controlled access

<p align="center">
  <img src="assets/results/aws-foundation-gallery.png" alt="AWS EC2 foundation, minimal security group ingress and Systems Manager evidence" width="100%">
</p>

A dedicated EC2 workload was configured with an IAM role, IMDSv2, controlled security-group ingress and an online Systems Manager node. Port `5678` was absent from the public security-group rules.

### Runtime, persistence and resilience

<p align="center">
  <img src="assets/results/runtime-resilience-gallery.png" alt="Host capacity, Docker persistence and private health path evidence" width="100%">
</p>

The n8n container used a versioned image, persistent application storage and an automatic restart policy. Capacity was increased after diagnosing an OOM-driven `502 Bad Gateway`, then validated with a healthy container state and repeated readiness checks.

### Secure application edge

<p align="center">
  <img src="assets/results/secure-edge-gallery.png" alt="Nginx, DNS, TLS and browser-trusted certificate evidence" width="100%">
</p>

Nginx handled trusted HTTPS, WebSockets, forwarding headers, long-running execution timeouts and larger OAuth authorization URLs. DNS was checked against independent public resolvers and certificate renewal was scheduled automatically.

### Web request inspection

<p align="center">
  <img src="assets/results/waf-validation-gallery.png" alt="ModSecurity and OWASP CRS configuration plus a safe detection test" width="100%">
</p>

The demonstrated WAF mode was `DetectionOnly`. A harmless XSS-pattern request triggered rules `941100`, `941110`, `941160` and anomaly evaluation rule `949110`, producing an inbound score of `15` while the application remained available.

### OAuth and Google API integration

<p align="center">
  <img src="assets/results/oauth-integration-gallery.png" alt="Connected n8n OAuth credential, matching Google Cloud redirect URI and successful Google Sheets workflow" width="100%">
</p>

The same exact HTTPS callback was configured in n8n and Google Cloud. A read-only Google Sheets workflow then returned three dummy records and completed successfully.

### Reusable delivery system

<p align="center">
  <img src="assets/results/delivery-playbooks-gallery.png" alt="AWS deployment and host operations playbooks with validation and rollback gates" width="100%">
</p>

The work was converted into a **163-page AWS deployment master playbook** and a **91-page host installation and operations playbook**. The procedures cover prerequisites, execution, validation, evidence, rollback, recovery and handover without publishing the proprietary implementation package here.

---

## What makes my approach different

My automation work starts with the same question as my security work:

> What could expose data, interrupt operations or make recovery difficult?

That changes how I deliver n8n projects:

- I secure the platform before relying on it for workflows.
- I reduce unnecessary public exposure.
- I validate real request paths instead of assuming configuration is correct.
- I plan for persistence, recovery, rollback and handover.
- I can build the automation workflows that run on top of the platform.
- I approach integrations with both business value and data protection in mind.

My cybersecurity background is not separate from my automation work. It is the reason I design the surrounding infrastructure carefully.

---

## Production experience

This delivery approach has been executed successfully in a client production environment and accepted after implementation validation. Client names, domains and deployment records are intentionally excluded.

---

## What I can deliver

- Secure self-hosted n8n deployment on AWS
- Existing n8n server review and hardening
- Domain, DNS and trusted HTTPS setup
- Nginx reverse proxy configuration
- Google and third-party OAuth integrations
- Custom n8n workflow automation
- PostgreSQL-based deployment design
- Backup, restore and upgrade procedures
- WAF detection, tuning and staged promotion guidance
- Deployment documentation and client handover

**I can build the automation and engineer the secure platform it depends on.**

[View services and engagement options →](SERVICES.md)

---

## Explore the project

| Document | Best for |
|---|---|
| [Full PDF case study](case-study/Secure_Self_Hosted_n8n_on_AWS_Case_Study.pdf) | Visual walkthrough of the implementation and evidence |
| [Case study](CASE-STUDY.md) | Project story, challenges and outcomes |
| [Business value](BUSINESS-VALUE.md) | Operational risk and business impact |
| [Architecture](ARCHITECTURE.md) | Request flow, trust boundaries and design choices |
| [Security and validation](SECURITY-AND-VALIDATION.md) | Controls, tests, results and accuracy boundaries |
| [Delivery method](DELIVERY-METHOD.md) | How the work moves from discovery to handover |
| [Services](SERVICES.md) | Ways I can support an n8n or automation project |

---

## Connect

Looking for secure self-hosted automation or custom n8n workflows?

**LinkedIn:** [linkedin.com/in/abdul4rehman215](https://www.linkedin.com/in/abdul4rehman215/)

Documentation, diagrams and evidence are shared under the terms in [NOTICE.md](NOTICE.md).
