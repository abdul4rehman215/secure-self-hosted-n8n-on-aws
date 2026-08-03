# Security and Validation

## Security controls demonstrated

| Area | Implemented control | Evidence |
|---|---|---|
| AWS instance | IAM role and IMDSv2 required | EC2 instance summary |
| Public ingress | HTTP/HTTPS public; SSH restricted | Security-group rules |
| Administration | Systems Manager node online | Fleet Manager evidence |
| n8n exposure | Loopback-only `127.0.0.1:5678` | Listener validation |
| Database exposure | No public `5432` listener detected | Listener validation |
| HTTPS | Browser-trusted Let’s Encrypt certificate | Certificate and browser evidence |
| Redirect | HTTP returned `301` to HTTPS | Request-path validation |
| Reverse proxy | Nginx config test passed | Nginx evidence |
| OAuth | Matching HTTPS callback in n8n and Google Cloud | OAuth evidence |
| WAF | ModSecurity attached to HTTPS with OWASP CRS | WAF configuration |
| Runtime | Persistent volume and automatic restart behavior | Docker evidence |
| Capacity | 4 GiB class host with 2 GiB swap | Host evidence |

## Read-only assessment

The Phase 0 assessment completed with:

```text
Passes:   32
Warnings: 0
Failures: 0
```

The checks covered:

- host identity and capacity;
- swap, disk and inode availability;
- IMDSv2;
- Docker and Nginx service state;
- n8n image, version and container status;
- persistent storage;
- environment-file permissions and required key presence;
- listener exposure;
- direct and public readiness;
- Nginx routing and OAuth buffers;
- DNS and certificate metadata;
- Certbot renewal scheduling;
- ModSecurity and OWASP CRS;
- OOM evidence since boot;
- repeated readiness checks.

## Health and exposure results

```text
Direct n8n readiness:       HTTP 200
Local TLS reverse proxy:    HTTP 200
Public HTTPS readiness:     HTTP 200
Public HTTP entry:          HTTP 301
n8n listener:               127.0.0.1:5678
Public database listener:   none detected
```

## WAF validation

The WAF engine was configured as:

```text
SecRuleEngine DetectionOnly
SecRequestBodyAccess On
SecResponseBodyAccess Off
SecAuditEngine RelevantOnly
```

A harmless XSS-pattern query was sent with a unique test identifier. The sanitized parser returned:

| Rule | Detection |
|---|---|
| `941100` | XSS attack detected through libinjection |
| `941110` | Script tag vector |
| `941160` | HTML / NoScript injection pattern |
| `949110` | Inbound anomaly score exceeded |

```text
Detected CRS messages: 4
Inbound anomaly score: 15
Application response: HTTP 200
Parser result: PASS
```

This proves inspection and audit logging. It does not claim that the demonstrated request was blocked.

## OAuth validation

The n8n credential displayed `Account connected`. Google Cloud used a Web application client with the matching authorized redirect URI.

A read-only Google Sheets node returned three dummy records and completed successfully.

This verified:

- a usable OAuth credential;
- access to the selected spreadsheet and sheet;
- the callback through the trusted Nginx endpoint; and
- the n8n-to-Google API request path.

## Resilience validation

The validated runtime state showed:

```text
Running=true
OOMKilled=false
ExitCode=0
RestartCount=0
```

The OOM-to-502 incident was corrected through capacity sizing rather than by bypassing the reverse proxy.

## Accuracy boundaries

- The live case-study instance used persistent SQLite state.
- PostgreSQL belongs to the reusable client baseline for new deployments.
- The demonstrated WAF mode was `DetectionOnly`.
- The safe test was detected and logged, not blocked.
- A trusted certificate protects the connection; it does not replace application, access or recovery controls.
- The results demonstrate the controls visible in this environment. They do not claim immunity from every threat.

## Evidence gallery

Individual evidence images are stored under [`assets/evidence/`](assets/evidence/). The 16-page [PDF case study](case-study/Secure_Self_Hosted_n8n_on_AWS_Case_Study.pdf) provides the complete visual walkthrough.
