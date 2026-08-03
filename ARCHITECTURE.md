# Architecture

## Live deployment

<p align="center">
  <img src="assets/architecture/secure-n8n-architecture.png" alt="Secure n8n deployment architecture" width="100%">
</p>

The live case-study implementation uses a single EC2 host with a deliberately simple request path.

```text
Internet traffic
    ↓
Public DNS
    ↓
AWS security group
    ↓
Nginx :80 / :443
    ↓
Trusted TLS + forwarded headers + WebSockets
    ↓
ModSecurity + OWASP CRS
    ↓
127.0.0.1:5678
    ↓
Dockerized n8n
```

## Component responsibilities

| Component | Responsibility |
|---|---|
| Public DNS | Maps the approved hostname to the stable AWS address. |
| AWS security group | Allows public web traffic while keeping the n8n application port out of the public rule set. |
| Nginx | Terminates TLS, redirects HTTP, preserves public request context, supports WebSockets and proxies to loopback. |
| ModSecurity + OWASP CRS | Inspects HTTPS requests and writes audit evidence for suspicious patterns. |
| Dockerized n8n | Runs the workflow platform as a versioned workload. |
| Persistent n8n volume | Retains application state when the container is recreated. |
| Google OAuth / APIs | Provides controlled access to approved Google services. |
| AWS Systems Manager | Provides a separate managed administration path. |

## Trust boundaries

### Public boundary

Only Nginx is intended to accept public application traffic. The demonstrated listeners were:

```text
0.0.0.0:80     Nginx
0.0.0.0:443    Nginx
127.0.0.1:5678 n8n through Docker proxy
```

No wildcard listener was detected for `5678` or `5432`.

### Reverse-proxy boundary

Nginx forwards only to the loopback target:

```nginx
proxy_pass http://127.0.0.1:5678;
```

It also preserves the public HTTPS context through forwarding headers and supports n8n editor WebSockets.

### Application boundary

n8n stores workflows, credentials and execution state. The live case-study instance used a persistent SQLite database within `/home/node/.n8n`.

The n8n encryption key is separate recovery material. Restoring a database without the matching key may restore workflow records while leaving credentials unusable.

### Administrative boundary

Systems Manager was used as the managed-node path. This separates operator access from the public n8n request path.

## OAuth flow

```text
User selects “Sign in with Google”
        ↓
Google authorization endpoint
        ↓
Exact HTTPS callback on the n8n hostname
        ↓
Nginx and trusted TLS
        ↓
n8n OAuth credential handler
        ↓
Google Sheets API
```

The callback must match in both n8n and Google Cloud:

```text
https://<n8n-domain>/rest/oauth2-credential/callback
```

Larger Nginx request buffers were configured after an HTTP `414` occurred during OAuth URL generation.

## Reusable client baseline

The client-delivery framework extends the single-host demonstration with:

- dedicated client AWS resources;
- PostgreSQL instead of SQLite for new deployments;
- explicit volume and project identity;
- encrypted storage and secret handling;
- monitoring and alerting;
- backup and isolated restore;
- controlled upgrades and rollback;
- staged WAF promotion after observation and tuning.

## Enhanced architecture options

Larger or more regulated workloads may require a separate architecture using:

- an Application Load Balancer;
- AWS WAF;
- private application subnets;
- RDS PostgreSQL;
- Redis and n8n queue mode;
- multiple workers;
- controlled egress;
- stronger availability targets.

These options are design choices, not claims about the live case-study instance.

## Design principles

1. Keep the public path short and visible.
2. Do not expose application or database ports without a specific reason.
3. Preserve public HTTPS context through the proxy.
4. Treat persistent data and encryption keys as one recovery set.
5. Observe WAF behavior before enabling blocking.
6. Validate the full request path rather than one component in isolation.
7. Use a more complex architecture only when the business requirement justifies it.
