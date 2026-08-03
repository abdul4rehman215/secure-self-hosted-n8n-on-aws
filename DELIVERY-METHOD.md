# Delivery Method

<p align="center">
  <img src="assets/architecture/client-delivery-lifecycle.png" alt="Client delivery lifecycle from discovery to handover" width="100%">
</p>

## 1. Discover

The work starts with the business process, not the server.

Typical inputs include:

- workflows and integrations;
- users and ownership;
- expected webhook traffic;
- data sensitivity;
- domain and DNS ownership;
- Google or third-party OAuth requirements;
- retention expectations;
- recovery targets;
- budget and availability needs.

**Output:** a short decision record that defines what is being built and what success means.

## 2. Design

The deployment model is selected around the requirement.

Decisions include:

- client isolation;
- AWS Region and network layout;
- instance capacity;
- storage model;
- public hostname;
- administrative access;
- PostgreSQL requirement;
- monitoring and backup;
- WAF observation and promotion policy.

**Output:** approved architecture, naming, responsibilities and rollback points.

## 3. Provision

Dedicated AWS resources are created and tagged for the client environment.

The production baseline covers IAM, Session Manager, VPC networking, security groups, encrypted storage, logs and backup resources.

**Output:** an AWS foundation ready for host deployment.

## 4. Deploy

The host and application platform are installed in a controlled order:

- Ubuntu baseline;
- Docker Engine and Compose;
- persistent storage;
- PostgreSQL and n8n;
- Nginx;
- DNS and trusted TLS;
- ModSecurity and OWASP CRS;
- OAuth and business integrations.

**Output:** a working environment with recorded versions and configuration ownership.

## 5. Harden

Hardening focuses on practical exposure and recovery controls:

- public ports limited to the approved edge;
- n8n bound privately;
- secure cookies and correct proxy values;
- risky features disabled unless approved;
- secrets and encryption keys protected;
- request inspection enabled;
- execution retention configured;
- public administrative features restricted.

**Output:** reduced attack surface and documented exceptions.

## 6. Validate

Validation is evidence-based and covers the complete path:

- service startup;
- listeners;
- direct and public readiness;
- DNS;
- TLS and renewal;
- WebSockets;
- OAuth;
- WAF detection;
- persistence;
- reboot behavior;
- backup and isolated restore;
- credential decryption;
- upgrade and rollback.

**Output:** an acceptance report with clear pass, hold or rollback decisions.

## 7. Handover

The client receives the operating information needed to own the platform:

- architecture summary;
- access ownership;
- routine checks;
- backup and restore procedure;
- upgrade procedure;
- troubleshooting guide;
- exception register;
- recovery information;
- support boundary.

**Output:** an understandable deployment, not a black box.

## 8. Operate

Operations include:

- health and capacity review;
- certificate monitoring;
- log review;
- backup verification;
- restore tests;
- version review;
- change records;
- incident response;
- controlled decommissioning.

## Controlled documentation

The delivery system includes:

- a **163-page AWS client deployment master playbook**; and
- a **91-page host installation and operations playbook**.

The internal material includes scripts, validation gates, recovery actions and rollback logic. This repository shows the method and evidence without publishing the proprietary implementation package.

## Delivery principles

- No failed gate is hidden.
- No destructive action is treated as routine.
- No client secrets are stored in project evidence.
- Versions are reviewed and recorded.
- Backups are not considered complete until recovery is tested.
- WAF blocking is promoted only after observation and tuning.
- The final handover explains both how the platform works and how it can fail.
