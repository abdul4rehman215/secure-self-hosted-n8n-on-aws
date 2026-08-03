# Case Study: Secure Self-Hosted n8n on AWS

## Project summary

This project began with a practical requirement: run n8n on AWS without treating the workflow engine as the whole system.

The work included the cloud host, network exposure, DNS, trusted HTTPS, reverse proxying, WebSockets, request inspection, OAuth, persistence, capacity troubleshooting and operational documentation. The result was a live single-host implementation and a reusable client-delivery framework.

[Open the 16-page visual case study](case-study/Secure_Self_Hosted_n8n_on_AWS_Case_Study.pdf)

## The problem

A default installation can be made available quickly, but it may leave important questions unanswered:

- Is the n8n application port exposed directly?
- Are browser, webhook and OAuth requests encrypted?
- Is the reverse proxy preserving the public HTTPS context?
- Can the editor use WebSockets reliably?
- What happens when the host runs out of memory?
- Is suspicious web traffic visible?
- Can the deployment be repeated and recovered?

The project addressed those questions as one operating system rather than separate afterthoughts.

## The implemented request path

```text
Users and webhooks
        ↓
Public DNS
        ↓
AWS security group — public 80 / 443 only
        ↓
Nginx — TLS, proxying, WebSockets and long timeouts
        ↓
ModSecurity + OWASP CRS — detection and audit logging
        ↓
127.0.0.1:5678
        ↓
Dockerized n8n with persistent application state
```

Administration was demonstrated through AWS Systems Manager rather than through the n8n application port.

## Implementation highlights

### AWS foundation

The EC2 workload used a `t3.medium` instance, an attached IAM role, IMDSv2, VPC placement, restricted inbound rules and an online Systems Manager node.

Only HTTP and HTTPS were public. SSH was restricted to a specific `/32` source, while n8n port `5678` and database port `5432` were not exposed in the security group.

### Docker runtime

n8n ran as a versioned Docker workload with:

- n8n `2.26.8`
- automatic restart behavior
- `OOMKilled=false`
- `ExitCode=0`
- persistent `n8n_data` storage mounted at `/home/node/.n8n`
- private publication as `127.0.0.1:5678`

The live case-study instance used SQLite inside the persistent n8n volume. The reusable delivery baseline adds PostgreSQL for new client deployments.

### Nginx application edge

Nginx handled:

- public ports `80` and `443`
- HTTPS termination
- forwarding headers
- WebSocket upgrade headers
- one-hour read and send timeouts
- disabled proxy buffering
- OAuth request buffers using `large_client_header_buffers 4 32k`

The OAuth buffer setting was added after diagnosing an HTTP `414` during authorization URL generation.

### DNS and TLS

The custom hostname returned the same IPv4 result through Cloudflare and Google public resolvers. No unintended IPv6 record was configured.

The live site used a browser-trusted Let’s Encrypt certificate, HTTP redirected to HTTPS, and Certbot renewal was scheduled through systemd.

### ModSecurity and OWASP CRS

ModSecurity v3 was attached to the HTTPS Nginx virtual host and loaded 917 local rules from OWASP CRS `3.3.8`.

The demonstrated mode was intentionally `DetectionOnly`. That allowed real editor, OAuth, webhook and WebSocket traffic to be observed before any future blocking promotion.

A controlled XSS-pattern request generated four detections:

- `941100` — XSS detected through libinjection
- `941110` — script tag vector
- `941160` — HTML injection
- `949110` — inbound anomaly score exceeded

The total inbound score was `15`, the audit parser passed, and n8n remained available with HTTP `200`.

### Google OAuth integration

The n8n Google Sheets credential and Google Cloud Web OAuth client used the same exact callback:

```text
https://<n8n-domain>/rest/oauth2-credential/callback
```

The Client ID and Client Secret were excluded from evidence. A read-only Google Sheets workflow returned three dummy rows and completed successfully, confirming the full n8n-to-Google API path.

## Troubleshooting case: OOM to 502

The first deployment ran with insufficient memory. Linux terminated the n8n process, so Nginx lost its upstream and returned `502 Bad Gateway`.

The root cause was not fixed by bypassing Nginx or exposing n8n directly. The instance was resized to a 4 GiB class and a 2 GiB swap file was added as a resilience layer.

The corrected state showed:

- `OOMKilled=false`
- `ExitCode=0`
- `RestartCount=0`
- direct readiness HTTP `200`
- public HTTPS readiness HTTP `200`
- repeated successful checks

The lesson was straightforward: swap can provide short-term protection, but correct compute sizing remains the primary control.

## Validation results

| Check | Result |
|---|---|
| Read-only assessment | 32 passed, 0 warnings, 0 failures |
| Direct n8n readiness | HTTP 200 |
| Public HTTPS readiness | HTTP 200 |
| HTTP redirect | HTTP 301 |
| n8n listener | `127.0.0.1:5678` |
| Public database listener | None detected |
| ModSecurity / CRS rules | 917 loaded |
| Safe detection test | 4 detections, anomaly score 15 |
| Runtime state | Healthy, not OOM-killed |
| Google Sheets workflow | Executed successfully |

## From implementation to repeatable delivery

The completed work was converted into:

- a 163-page AWS client deployment master playbook; and
- a 91-page host installation and operations playbook.

The material covers discovery, AWS provisioning, IAM, networking, storage, host setup, n8n, PostgreSQL, Nginx, TLS, WAF controls, validation, backup, restore, upgrades, incident response and decommissioning.

The proprietary scripts and internal operating package are not published in this repository.

## Outcome

The project demonstrates an end-to-end capability:

- engineer the cloud host;
- control the application edge;
- integrate external platforms;
- troubleshoot failures;
- validate the result; and
- turn the implementation into a repeatable client-delivery method.

The practical value is not simply that n8n runs. It is that the platform has a clear request path, visible controls, recovery thinking and evidence that the important parts work together.
