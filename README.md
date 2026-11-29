# Safely Self-Hosting & Dockerizing the DBHub MCP Server for Claude Code (Local & AWS Engineering Guide)

Connecting **Claude Code** to our databases lets engineers inspect schemas, trace bugs, and validate migrations directly from the terminal. Done carelessly, it also creates a direct, unauthenticated pipe into our most sensitive data.

In July 2026, [UpGuard researchers](https://www.upguard.com/labs/research/data-leakage-risks-with-dbhub-mcp-servers) scanned the public internet and found **31 publicly exposed [DBHub](https://github.com/bytebase/dbhub) MCP servers**—over 80% of them allowing arbitrary `execute_sql` against live databases, including PII and medical records. Because DBHub's HTTP mode also serves a web **Workbench** UI and a trace log of recent queries, putting an unhardened container on a public IP turns a private database into a public SQL console.

This guide lays out our engineering blueprint for **Dockerizing and self-hosting DBHub safely**, connecting it to **Claude Code**, and running it in production on **AWS** (ECS Fargate + Amazon RDS IAM auth + private VPC networking).

---

## 1. Local `stdio` vs. Self-Hosted Streamable HTTP

An MCP server is just a process. How we host it splits on transport:

| Dimension | Local `stdio` (Laptop) | Self-Hosted Streamable HTTP (Docker / AWS) |
| :--- | :--- | :--- |
| **Transport** | `stdin`/`stdout` pipes | Stateless HTTP `POST /mcp` (MCP `2026-07-28`) |
| **Lifecycle** | Spawned per session by Claude Code | Long-running container behind an orchestrator |
| **Credentials** | Local `.env` / shell on every laptop | Centralized secret store + AWS IAM roles |
| **Governance** | None (each dev drifts on versions & creds) | One pinned image, centralized logs, single kill switch |
| **Best for** | Solo local dev against local Docker DBs | Shared team access to staging/prod read replicas |

> [!NOTE]
> **Why stateless HTTP matters for hosting:** Legacy `HTTP+SSE` (`GET /sse`) is deprecated, and the `2026-07-28` MCP specification removed stateful protocol sessions (`Mcp-Session-Id`). DBHub serves this stateless revision natively—meaning **any container behind an ALB can serve any request with zero sticky sessions**.

### What Changes the Moment an MCP Server Leaves Your Laptop

Moving from a local `npx` command to a shared container isn't a lift-and-shift. Four operational concerns appear immediately:

1. **Auth in two directions**: *Inbound auth* (how Claude Code authenticates to DBHub/gateway) and *outbound auth* (how DBHub authenticates to RDS) are separate problems requiring separate controls.
2. **Bind address & DNS rebinding**: Inside a container, DBHub must listen on `0.0.0.0` so Docker/ALB can route to it—while on the host, you bind only `127.0.0.1` (or keep it in a private VPC subnet) and enforce `Host`/`Origin` validation (`--allowed-hosts`) to block DNS-rebinding attacks.
3. **Never pass secrets in CLI args or run unpinned packages**: CLI `--dsn` strings leak in process listings and manifests; unpinned `npx -y @bytebase/dbhub@latest` or `:latest` tags cause replica drift. Always pin versions and inject secrets via environment variables backed by a secret store.
4. **Retiring local copies**: Once a shared DBHub server is live, engineers should remove local `npx` DBHub entries so credentials aren't still scattered across laptops.

---

## 2. Defense-in-Depth Architecture

We don't rely on LLM instructions or a single config flag to protect data. Instead, we enforce five independent boundaries:

```mermaid
flowchart LR
    CC["Claude Code (Engineer Laptop)"] -->|"TLS + Bearer / OAuth or SSM Tunnel"| Edge["Private Access Layer (SSM / VPN / Internal ALB + WAF)"]
    Edge -->|"Private Network"| DBH["Hardened DBHub Container (readonly + max_rows + pinned image)"]
    DBH -->|"TLS verify-full + IAM Auth / Read-Only Role"| DB["Database / AWS RDS Read Replica"]
```

1. **Database layer**: Dedicated read-only database user (against a **read replica** for prod) with explicit table/view grants.
2. **DBHub layer**: `dbhub.toml` tool guardrails (`readonly = true`, `max_rows`, `query_timeout`, selective tool exposure, or parameterized custom tools).
3. **Container layer**: Pinned image, `read_only` root filesystem, `cap_drop: [ALL]`, `no-new-privileges`, and read-only config mounts.
4. **Network & Auth layer**: Private subnets or `127.0.0.1` binding, `DBHUB_AUTH_TOKEN` (or Cognito OAuth proxy), `DBHUB_ALLOWED_HOSTS`, TLS, and edge rate limiting (AI agents retry and fan out aggressively).
5. **Client layer (Claude Code)**: Environment variable expansion in `.mcp.json` (no committed tokens) and prompt-injection hygiene.

---

## 3. Lock Down the Database First

DBHub's `readonly = true` mode is a **guardrail against accidental writes, not a permission boundary**. Always enforce least privilege at the database engine itself.

### PostgreSQL Example (Dedicated Read-Only Role)

```sql
CREATE ROLE claude_mcp_ro WITH LOGIN PASSWORD 'replace-with-strong-password';

GRANT CONNECT ON DATABASE app_db TO claude_mcp_ro;
GRANT USAGE ON SCHEMA public TO claude_mcp_ro;

-- Grant SELECT only on approved tables or sanitized views (exclude secrets, tokens, raw PII)
GRANT SELECT ON TABLE public.orders, public.products, public.events TO claude_mcp_ro;

-- Enforce read-only transactions and timeouts at the DB role level
ALTER ROLE claude_mcp_ro SET default_transaction_read_only = on;
ALTER ROLE claude_mcp_ro SET statement_timeout = '15s';
```

---

## 4. Configure DBHub Guardrails (`dbhub.toml`)

Tool-level guardrails (`readonly`, `max_rows`, `query_timeout`, `pool_max_connections`) **cannot be set via CLI flags**—they require a `dbhub.toml` file. Use `${VAR}` interpolation so `dbhub.toml` is safe to commit to Git:

```toml
# dbhub.toml

[[sources]]
id = "staging_ro"
description = "Staging PostgreSQL read-only replica"
type = "postgres"
host = "${DB_HOST}"
port = 5432
database = "${DB_NAME}"
user = "${DB_USER}"
password = "${DB_PASSWORD}"
sslmode = "verify-full"
sslrootcert = "/certs/ca.pem"
connection_timeout = 10
query_timeout = 15
pool_max_connections = 5
lazy = true

# Once a [[tools]] block is defined for a source, ONLY listed tools are exposed.
[[tools]]
name = "search_objects"
source = "staging_ro"

[[tools]]
name = "execute_sql"
source = "staging_ro"
readonly = true
max_rows = 200
```

### Tighter Option for Sensitive Databases: Parameterized Custom Tools

If you don't want to expose freeform `execute_sql` at all, omit it and expose only typed, parameterized SQL queries (DBHub validates types and binds parameters safely):

```toml
[[tools]]
name = "get_order_summary"
description = "Fetch anonymized order status and totals by order ID"
source = "staging_ro"
statement = """
  SELECT id, status, total_cents, created_at
  FROM orders
  WHERE id = $1
"""

[[tools.parameters]]
name = "order_id"
type = "integer"
description = "Numeric order ID"
```

---

## 5. Dockerizing DBHub Safely (Local & Self-Hosted)

### Option A: Zero-Port Local Docker (`stdio`) for Solo Local Dev

For local development against a local database, run DBHub ephemerally in Docker over `stdio`. No HTTP port is opened, no Workbench UI is served, and `--rm` destroys the container when Claude Code exits:

```bash
claude mcp add --transport stdio dbhub -- \
  docker run -i --rm --init \
  --read-only \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --env-file "$HOME/.config/dbhub/.env.dbhub" \
  -v "$HOME/.config/dbhub/dbhub.toml:/config/dbhub.toml:ro" \
  -v "$HOME/.config/dbhub/ca.pem:/certs/ca.pem:ro" \
  bytebase/dbhub:0.21.2 \
  --transport stdio --config /config/dbhub.toml
```

*(Pin the exact `bytebase/dbhub:<version>` tag your team approves.)*

### Option B: Hardened Docker Compose (`http`) for Self-Hosted Servers

When running DBHub as a persistent HTTP service, bind the host port to `127.0.0.1` only, require `DBHUB_AUTH_TOKEN`, and set `DBHUB_ALLOWED_HOSTS` to your reverse proxy's hostname:

```yaml
# docker-compose.yml
services:
  dbhub:
    image: bytebase/dbhub:0.21.2 # Pin to a vetted release tag
    container_name: dbhub
    init: true
    restart: unless-stopped

    # Bind ONLY to loopback; terminate TLS via Caddy/nginx or tunnel via SSH/VPN
    ports:
      - "127.0.0.1:8080:8080"

    # Container hardening
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    tmpfs:
      - /tmp

    volumes:
      - ./dbhub.toml:/config/dbhub.toml:ro
      - ./certs/ca.pem:/certs/ca.pem:ro

    environment:
      TRANSPORT: http
      PORT: "8080"
      DBHUB_HOST: "0.0.0.0" # Required inside container so Docker bridge can route to it
      DBHUB_AUTH_TOKEN: "${DBHUB_AUTH_TOKEN:?Set DBHUB_AUTH_TOKEN in .env}"
      DBHUB_ALLOWED_HOSTS: "${DBHUB_ALLOWED_HOSTS:-dbhub.internal.example.com}"
      DB_HOST: "${DB_HOST:?Set DB_HOST in .env}"
      DB_NAME: "${DB_NAME:?Set DB_NAME in .env}"
      DB_USER: "${DB_USER:?Set DB_USER in .env}"
      DB_PASSWORD: "${DB_PASSWORD:?Set DB_PASSWORD in .env}"

    command: ["--config", "/config/dbhub.toml"]

    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:8080/healthz || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 3
```

> [!TIP]
> **Zero-downtime token rotation:** `DBHUB_AUTH_TOKEN` accepts a comma-separated list (e.g., `token_old,token_new`). Add the new token, redeploy, update clients, then remove the old token. Keep in mind this is a flat shared-secret check—for per-user identity and audit trails, front DBHub with an OAuth/OIDC gateway (covered in the AWS section below).

### Smoke-Test Before Wiring Up Claude Code

Always test the container directly with `curl` first so you separate container/network issues from Claude Code config issues:

```bash
# 1. Health check (/healthz is intentionally exempt from auth)
curl -sf http://127.0.0.1:8080/healthz

# 2. Verify unauthenticated requests are rejected (expect 401)
curl -i http://127.0.0.1:8080/api/sources

# 3. Verify Streamable HTTP MCP tools/list with Bearer token
curl -s -X POST http://127.0.0.1:8080/mcp \
  -H "Authorization: Bearer ${DBHUB_AUTH_TOKEN}" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2026-07-28" \
  -H "Mcp-Method: tools/list" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {
      "_meta": {
        "io.modelcontextprotocol/protocolVersion": "2026-07-28",
        "io.modelcontextprotocol/clientInfo": { "name": "curl", "version": "1.0.0" },
        "io.modelcontextprotocol/clientCapabilities": {}
      }
    }
  }'
```

---

## 6. Deploying DBHub Safely on AWS (Deep Dive)

For teams already on AWS, the cleanest and safest way to run DBHub is on **Amazon ECS on Fargate** inside **private VPC subnets**, connecting to an **Amazon RDS / Aurora Read Replica** using **native AWS RDS IAM authentication** (zero static database passwords!).

This aligns directly with [AWS's Guidance for Deploying MCP Servers on AWS](https://docs.aws.amazon.com/solutions/deploying-model-context-protocol-servers-on-aws/) (containerized Fargate in private subnets, ECR images, Secrets Manager, CloudWatch Logs, ALB + WAF, and optional Cognito OAuth 2.0).

### Choosing Your AWS Access Pattern

Pick the pattern that fits your team size and compliance requirements:

| Pattern | How Engineers Connect | Inbound Auth | Best For |
| :--- | :--- | :--- | :--- |
| **Pattern 1: Private Fargate + SSM Port Forwarding** | `aws ssm start-session` maps remote `:8080` → local `127.0.0.1:8080` | AWS IAM (SSM) + `DBHUB_AUTH_TOKEN` | Small/medium engineering teams; **zero public endpoints, zero ALB/VPN setup** |
| **Pattern 2: Internal ALB + Client VPN / Tailscale** | HTTPS to `dbhub.internal.corp` over VPN | `DBHUB_AUTH_TOKEN` or ALB OIDC/Cognito | Teams already on AWS Client VPN or Tailscale |
| **Pattern 3: AWS Solutions Reference (CloudFront/ALB + WAF + Cognito OAuth)** | HTTPS to `mcp.corp.com` with browser OAuth 2.0 login | Amazon Cognito OAuth 2.0 + AWS WAF rate limiting | Multi-team / enterprise rollouts needing per-user identity & audit trails |

```mermaid
flowchart LR
    subgraph Dev["Engineer Laptop"]
        CC["Claude Code"]
    end

    subgraph AWS["AWS VPC (Private Subnets Only)"]
        subgraph Access["Access Layer (Pick Pattern 1, 2, or 3)"]
            SSM["SSM Session Manager / Internal ALB + WAF + Cognito"]
        end
        subgraph Compute["ECS Fargate (Multi-AZ)"]
            DBH["DBHub Container (ECR Image, Stateless HTTP)"]
        end
        subgraph Data["Data Layer"]
            RDS["RDS / Aurora Read Replica (IAM Auth + TLS)"]
        end
        IAM["ECS Task IAM Role (rds-db:connect)"]
        SM["AWS Secrets Manager (DBHUB_AUTH_TOKEN)"]
        CW["CloudWatch Logs (Retention Policy)"]
    end

    CC -->|"Encrypted Tunnel or HTTPS"| SSM
    SSM -->|"HTTP :8080"| DBH
    DBH -->|"15m IAM Token + SSL verify-full"| RDS
    IAM -.->|"Short-lived creds"| DBH
    SM -.->|"Injected at start"| DBH
    DBH -.->|"Structured logs"| CW
```

---

### Step 6.1: Enable Passwordless RDS IAM Auth

1. Enable **IAM DB authentication** on your RDS / Aurora Read Replica.
2. Create the read-only IAM user in PostgreSQL:

```sql
CREATE USER claude_mcp_ro WITH LOGIN;
GRANT rds_iam TO claude_mcp_ro;

GRANT CONNECT ON DATABASE app_db TO claude_mcp_ro;
GRANT USAGE ON SCHEMA public TO claude_mcp_ro;
GRANT SELECT ON TABLE public.orders, public.products TO claude_mcp_ro;
ALTER ROLE claude_mcp_ro SET default_transaction_read_only = on;
ALTER ROLE claude_mcp_ro SET statement_timeout = '15s';
```

*(For MySQL/MariaDB on RDS, use `CREATE USER 'claude_mcp_ro' IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS';` and grant `SELECT` on specific tables.)*

---

### Step 6.2: Build a Custom ECR Image (Pinned DBHub + RDS CA Bundle + `dbhub.toml`)

Baking the Amazon RDS CA bundle and non-sensitive `dbhub.aws.toml` into an immutable image in **Amazon ECR** keeps ECS Fargate deployments simple, reproducible, and compatible with a `readonlyRootFilesystem`.

**`dbhub.aws.toml`:**

```toml
[[sources]]
id = "rds_prod_ro"
description = "Production RDS PostgreSQL Read Replica"
type = "postgres"
host = "${RDS_HOST}"
port = 5432
database = "${RDS_DATABASE}"
user = "claude_mcp_ro"
aws_iam_auth = true
aws_region = "${AWS_REGION}"
# Omit aws_profile on ECS/EC2 — DBHub automatically uses the ECS Task IAM Role
sslmode = "verify-full"
sslrootcert = "/certs/rds-ca-bundle.pem"
connection_timeout = 10
query_timeout = 15
pool_max_connections = 5
lazy = true

[[tools]]
name = "search_objects"
source = "rds_prod_ro"

[[tools]]
name = "execute_sql"
source = "rds_prod_ro"
readonly = true
max_rows = 200
```

**`Dockerfile`:**

```dockerfile
# Pin to a specific DBHub release tag
FROM bytebase/dbhub:0.21.2

# Download the official AWS RDS regional CA bundle (example: us-east-1)
ADD --chmod=0444 https://truststore.pki.rds.amazonaws.com/us-east-1/us-east-1-bundle.pem /certs/rds-ca-bundle.pem

# Copy non-sensitive TOML config (no secrets inside!)
COPY --chmod=0444 dbhub.aws.toml /config/dbhub.aws.toml

# For MySQL/MariaDB RDS with verify-full, Node also reads NODE_EXTRA_CA_CERTS:
ENV NODE_EXTRA_CA_CERTS=/certs/rds-ca-bundle.pem

ENTRYPOINT ["dbhub"]
CMD ["--transport", "http", "--port", "8080", "--host", "0.0.0.0", "--config", "/config/dbhub.aws.toml"]
```

Build and push to your private **Amazon ECR** repository (with ECR image scanning enabled).

---

### Step 6.3: IAM Roles & Secrets Manager

Keep **Task Execution Role** (used by ECS to pull the image and fetch secrets) separate from **Task Role** (used by the running DBHub process to connect to RDS):

1. **Store `DBHUB_AUTH_TOKEN` in AWS Secrets Manager** (e.g., `prod/dbhub/auth-token`).
2. **ECS Task Role policy** — least privilege to connect *only* as `claude_mcp_ro` to one specific RDS resource ID:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowRdsIamReadOnlyConnect",
      "Effect": "Allow",
      "Action": ["rds-db:connect"],
      "Resource": [
        "arn:aws:rds-db:us-east-1:123456789012:dbuser:db-ABCDEFGHIJKLMNOP/claude_mcp_ro"
      ]
    }
  ]
}
```

3. **ECS Task Execution Role** — standard `AmazonECSTaskExecutionRolePolicy` plus `secretsmanager:GetSecretValue` scoped strictly to `arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/dbhub/auth-token-*`.

---

### Step 6.4: Hardened ECS Fargate Task Definition

```json
{
  "family": "dbhub-mcp",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole-dbhub",
  "taskRoleArn": "arn:aws:iam::123456789012:role/ecsTaskRole-dbhub",
  "containerDefinitions": [
    {
      "name": "dbhub",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/internal/dbhub:0.21.2",
      "essential": true,
      "readonlyRootFilesystem": true,
      "linuxParameters": {
        "initProcessEnabled": true,
        "capabilities": {
          "drop": ["ALL"]
        }
      },
      "portMappings": [
        {
          "containerPort": 8080,
          "protocol": "tcp"
        }
      ],
      "environment": [
        { "name": "AWS_REGION", "value": "us-east-1" },
        { "name": "RDS_HOST", "value": "myapp-ro.abc123.us-east-1.rds.amazonaws.com" },
        { "name": "RDS_DATABASE", "value": "app_db" },
        { "name": "DBHUB_ALLOWED_HOSTS", "value": "dbhub.internal.example.com,localhost,127.0.0.1" }
      ],
      "secrets": [
        {
          "name": "DBHUB_AUTH_TOKEN",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/dbhub/auth-token"
        }
      ],
      "healthCheck": {
        "command": ["CMD-SHELL", "wget -qO- http://127.0.0.1:8080/healthz || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 15
      },
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/dbhub-mcp",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "dbhub"
        }
      }
    }
  ]
}
```

### Step 6.5: VPC Security Groups & Networking

- Deploy the ECS service across **at least two private subnets** (multi-AZ) with `assignPublicIp: DISABLED`.
- **`sg-rds` (RDS Read Replica)**: Inbound TCP `5432` **only** from `sg-dbhub`.
- **`sg-dbhub` (ECS Fargate)**:
  - Inbound TCP `8080` **only** from `sg-alb` (if using an Internal ALB) or `sg-bastion` (if using SSM port forwarding).
  - Outbound TCP `5432` to `sg-rds`, and outbound TCP `443` to VPC Interface Endpoints (`ecr.api`, `ecr.dkr`, `secretsmanager`, `logs`, `sts`) or NAT Gateway.
- **CloudWatch Log Group `/ecs/dbhub-mcp`**: Set an explicit retention policy (e.g., 30 or 90 days) so logs don't grow unbounded.

---

### Step 6.6: Connecting Developers from Claude Code (AWS Patterns)

#### Pattern 1: Zero-Public-Surface Access via AWS SSM Session Manager

If you have a private SSM-managed jump host (no public IP, no SSH port `22`, no SSH keys) in the VPC, any engineer with AWS SSO credentials can tunnel directly to the internal DBHub endpoint:

```bash
# 1. Authenticate with AWS SSO
aws sso login --profile eng-readonly

# 2. Forward local port 8080 to the internal DBHub ALB/task IP via SSM
aws ssm start-session \
  --profile eng-readonly \
  --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["dbhub.internal.example.com"],"portNumber":["8080"],"localPortNumber":["8080"]}'
```

Then point Claude Code at `http://127.0.0.1:8080/mcp` (see Step 7).

#### Pattern 2 & 3: Internal ALB / CloudFront + AWS WAF + Amazon Cognito OAuth

When scaling beyond a small team, follow the [AWS Solutions MCP Guidance](https://docs.aws.amazon.com/solutions/deploying-model-context-protocol-servers-on-aws/):

- **Per-user OAuth 2.0**: Since DBHub's `--auth-token` is a shared secret, place an OAuth-aware proxy (or ALB Cognito authentication / MCP Auth Service) in front of DBHub so each engineer authenticates with **Amazon Cognito** (backed by your IdP/SSO) and every request carries a real user identity in access logs.
- **AWS WAF & Rate Limiting**: AI agents can loop and burst tool calls much faster than humans. Attach an **AWS WAF** Web ACL to the ALB/CloudFront with rate-based rules. Because DBHub's Streamable HTTP endpoint uses MCP `2026-07-28`, clients send `Mcp-Method` and `Mcp-Name` HTTP headers on every request—allowing WAF or API Gateway rules to **rate-limit or block specific tools (e.g., `execute_sql`) without parsing JSON bodies**.

---

## 7. Connect Claude Code Securely

### Via CLI

```bash
# Export your token in your shell (or load via 1Password/direnv — never hardcode)
export DBHUB_AUTH_TOKEN="your-bearer-token"

claude mcp add --transport http dbhub https://dbhub.internal.example.com/mcp \
  --header "Authorization: Bearer ${DBHUB_AUTH_TOKEN}"
```

*(If using SSM port forwarding, replace the URL with `http://127.0.0.1:8080/mcp`.)*

### Via Shared Project `.mcp.json` (Safe to Commit)

Commit `.mcp.json` at the repo root using `${DBHUB_AUTH_TOKEN}` expansion so every engineer gets the exact same pinned server configuration without committing any credentials:

```json
{
  "mcpServers": {
    "dbhub": {
      "type": "http",
      "url": "https://dbhub.internal.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${DBHUB_AUTH_TOKEN}"
      }
    }
  }
}
```

Verify the connection:

```bash
claude mcp list
```

Inside Claude Code, run `/mcp` to confirm `dbhub` is connected and exposes **only** the tools defined in `dbhub.toml`.

> [!WARNING]
> **Prompt Injection ("The Lethal Trifecta"):** Even with a read-only database user, if Claude Code processes untrusted external content (support tickets, user-submitted issues, third-party PRs) in the same session where it has access to private DB tables *and* an outbound tool (Slack, GitHub, curl), prompt injection can exfiltrate query results. Keep DBHub enabled only in trusted debugging sessions, restrict the DB role to non-sensitive tables/views, and keep tool approval prompts on.

---

## 8. Team Pre-Flight Security Checklist

Before rolling out DBHub to the engineering team, verify every item:

- [ ] **Read-only DB role on a read replica**: Least-privilege `SELECT` grants on approved tables/views only; `default_transaction_read_only = on` and `statement_timeout` set at the DB role level.
- [ ] **TOML guardrails configured**: `readonly = true`, `max_rows`, `query_timeout`, and explicit `[[tools]]` allow-list in `dbhub.toml`.
- [ ] **Zero static DB passwords on AWS**: `aws_iam_auth = true` with ECS Task Role scoped to a single `rds-db:connect` ARN.
- [ ] **Verified TLS end-to-end**: `sslmode = "verify-full"` with the RDS CA bundle (`sslrootcert` for Postgres; `NODE_EXTRA_CA_CERTS` for MySQL/MariaDB), plus HTTPS or SSM tunnel between Claude Code and DBHub.
- [ ] **No public exposure**: DBHub runs in private VPC subnets (or bound to `127.0.0.1` locally); Workbench UI is unreachable from the internet.
- [ ] **Inbound auth & DNS-rebinding protection**: `DBHUB_AUTH_TOKEN` (from Secrets Manager) and `DBHUB_ALLOWED_HOSTS` configured; Cognito/OIDC proxy + WAF added for multi-team deployments.
- [ ] **Hardened, pinned container**: Pinned `bytebase/dbhub:<version>` in private ECR, `readonlyRootFilesystem: true`, `cap_drop: [ALL]`, no secrets in CLI args.
- [ ] **Audit & cleanup**: CloudWatch Logs with retention enabled, RDS query logging on, and all engineers have removed old local `npx` DBHub configs.

---

## References

- [Guidance for Deploying Model Context Protocol Servers on AWS](https://docs.aws.amazon.com/solutions/deploying-model-context-protocol-servers-on-aws/) — AWS Solutions Library reference architecture (ECS Fargate, ECR, Secrets Manager, CloudWatch, ALB, WAF, Cognito OAuth)
- [DBHub Installation & Configuration Docs](https://dbhub.ai/installation) — Official DBHub Docker, TOML, Read-Only Mode, and RDS IAM auth documentation
- [Claude Code MCP Documentation](https://code.claude.com/docs/en/mcp) — `claude mcp add`, `.mcp.json` env expansion, and workspace trust
- [MCP Server Hosting: Where to Actually Run Them (TrueFoundry)](https://www.truefoundry.com/blog/mcp-server-hosting) — Local `stdio` vs. remote HTTP trade-offs, two-way auth, and retiring local copies
- [How to Host an MCP Server: Options Compared (Scalar)](https://scalar.com/learn/mcp/host-mcp-server) — Stateless MCP `2026-07-28` Streamable HTTP, `Host`/`Origin` validation, and launch checklist
- [Data Leakage Risks with DBHub MCP Servers (UpGuard)](https://www.upguard.com/labs/research/data-leakage-risks-with-dbhub-mcp-servers) — Real-world security findings on misconfigured DBHub instances
