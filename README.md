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

1. **Database layer**: Dedicated read-only database user against a **dedicated AI/analytics read replica** (isolated from customer-facing read replicas) with explicit table/view grants and revoked `PUBLIC` schema/temp permissions.
2. **DBHub layer**: Pinned DBHub **`>= 2.1.0`** with `dbhub.toml` tool guardrails (`readonly = true`, `max_rows`, `query_timeout`, selective tool exposure, or parameterized custom tools).
3. **Container layer**: Pinned image (`@sha256:...` digest in prod), non-root `USER node` (`1000:1000`), `read_only` root filesystem, `cap_drop: [ALL]`, `no-new-privileges`, and read-only config mounts.
4. **Network & Auth layer**: Private subnets or `127.0.0.1` binding, `DBHUB_AUTH_TOKEN` (or an MCP-compliant OAuth 2.0 gateway), `DBHUB_ALLOWED_HOSTS`, TLS, reverse-proxy path filtering (blocking `/` and `/api/*` so Workbench & query history stay inaccessible), and edge rate limiting.
5. **Client layer (Claude Code)**: Runtime `${VAR}` expansion in `.mcp.json` (no plaintext tokens in `~/.claude.json` or Git) and prompt-injection hygiene.

---

## 3. Lock Down the Database First

DBHub's `readonly = true` mode is a **guardrail against accidental writes, not a permission boundary**. Always enforce least privilege at the database engine itself, and point production workloads at a **dedicated AI/analytics read replica** so an unindexed aggregation or cross-join from an agent cannot degrade customer-facing replicas or trigger replication lag.

### PostgreSQL Example (Dedicated Read-Only Role)

```sql
CREATE ROLE claude_mcp_ro WITH LOGIN PASSWORD 'replace-with-strong-password';

-- Lock down default PUBLIC privileges (especially important on PostgreSQL < 15)
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
REVOKE TEMP ON DATABASE app_db FROM PUBLIC;

GRANT CONNECT ON DATABASE app_db TO claude_mcp_ro;
GRANT USAGE ON SCHEMA public TO claude_mcp_ro;

-- Grant SELECT only on approved tables or sanitized views (exclude secrets, tokens, raw PII)
GRANT SELECT ON TABLE public.orders, public.products, public.events TO claude_mcp_ro;

-- Defense-in-depth session defaults (overridable by raw SQL clients; see note below)
ALTER ROLE claude_mcp_ro SET default_transaction_read_only = on;
ALTER ROLE claude_mcp_ro SET statement_timeout = '15s';
ALTER ROLE claude_mcp_ro SET idle_in_transaction_session_timeout = '30s';
```

> [!NOTE]
> `ALTER ROLE ... SET default_transaction_read_only` and `statement_timeout` are **session defaults**—a raw database client can override them with `SET default_transaction_read_only = off;` or `SET statement_timeout = 0;`. DBHub's `readonly = true` SQL classifier (`libpg-query` AST parser in `>= 2.1.0`) blocks `SET` statements, but your **actual** engine-level write barrier is omitting all write privileges (`INSERT`/`UPDATE`/`DELETE`/`CREATE`/`TEMP`) and connecting strictly to a physical read replica.

---

## 4. Configure DBHub Guardrails (`dbhub.toml`)

Tool-level guardrails (`readonly`, `max_rows`, `query_timeout`, `pool_max_connections`) **cannot be set via CLI flags**—they require a `dbhub.toml` file. Use `${VAR}` interpolation with non-reserved variable names (avoiding DBHub's built-in `DB_HOST`/`DB_USER`/`DB_PASSWORD` single-DB fallback names so dropping `--config` fails closed instead of falling back to unguarded env-var mode):

```toml
# dbhub.toml

[[sources]]
id = "staging_ro"
description = "Staging PostgreSQL read-only replica"
type = "postgres"
host = "${STAGING_DB_HOST}"
port = 5432
database = "${STAGING_DB_NAME}"
user = "${STAGING_DB_USER}"
password = "${STAGING_DB_PASSWORD}"
sslmode = "verify-full"
sslrootcert = "/certs/ca.pem" # PostgreSQL only; MySQL/MariaDB use NODE_EXTRA_CA_CERTS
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

> [!IMPORTANT]
> **Minimum version `>= 2.1.0`:** Always pin `bytebase/dbhub:2.1.0` or newer (ideally by immutable `@sha256:...` digest in production). Older tags such as `0.21.2` predate `DBHUB_AUTH_TOKEN` (`v1.2.0`), DNS-rebinding protection (`DBHUB_ALLOWED_HOSTS`), MCP `2026-07-28` (`v1.0.0`), on-demand Postgres RDS IAM token refresh (`v1.5.0`), MySQL/MariaDB `verify-full` (`v2.0.0`), and `libpg-query` AST-based Postgres read-only classification (`v2.1.0`). Running an older tag with `DBHUB_AUTH_TOKEN` set **silently leaves authentication disabled**.

### Option A: Zero-Port Local Docker (`stdio`) for Solo Local Dev

For local development against a local database, run DBHub ephemerally in Docker over `stdio`. No HTTP port is opened, no Workbench UI is served, and `--rm` destroys the container when Claude Code exits:

```bash
claude mcp add --transport stdio dbhub -- \
  docker run -i --rm --init \
  --user 1000:1000 \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --env-file "$HOME/.config/dbhub/.env.dbhub" \
  -v "$HOME/.config/dbhub/dbhub.toml:/config/dbhub.toml:ro" \
  -v "$HOME/.config/dbhub/ca.pem:/certs/ca.pem:ro" \
  bytebase/dbhub:2.1.0 \
  --transport stdio --config /config/dbhub.toml
```

*(Upstream `bytebase/dbhub` does not set a `USER` directive in its `Dockerfile`, so `--user 1000:1000` is required to avoid running Node as `root`. Pin the exact version or `@sha256:...` digest your team approves.)*

### Option B: Hardened Docker Compose (`http`) for Self-Hosted Servers

When running DBHub as a persistent HTTP service, bind the host port to `127.0.0.1` only (never omit `127.0.0.1:`, as Docker's `ports:` rules bypass UFW/firewalld), run as non-root, require `DBHUB_AUTH_TOKEN`, and set `DBHUB_ALLOWED_HOSTS` to your reverse proxy's hostname:

```yaml
# docker-compose.yml
services:
  dbhub:
    image: bytebase/dbhub:2.1.0 # Pin to >= 2.1.0 (or @sha256:... digest in prod)
    container_name: dbhub
    init: true
    restart: unless-stopped

    # Bind ONLY to loopback; terminate TLS via Caddy/nginx or tunnel via SSH/VPN
    ports:
      - "127.0.0.1:8080:8080"

    # Container hardening (upstream image defaults to root; drop to node UID 1000)
    user: "1000:1000"
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m

    volumes:
      - ./dbhub.toml:/config/dbhub.toml:ro
      - ./certs/ca.pem:/certs/ca.pem:ro

    environment:
      TRANSPORT: http
      PORT: "8080"
      DBHUB_HOST: "0.0.0.0" # Required inside container so Docker bridge can route to it
      DBHUB_AUTH_TOKEN: "${DBHUB_AUTH_TOKEN:?Set DBHUB_AUTH_TOKEN in .env}"
      DBHUB_ALLOWED_HOSTS: "${DBHUB_ALLOWED_HOSTS:-dbhub.internal.example.com}"
      STAGING_DB_HOST: "${STAGING_DB_HOST:?Set STAGING_DB_HOST in .env}"
      STAGING_DB_NAME: "${STAGING_DB_NAME:?Set STAGING_DB_NAME in .env}"
      STAGING_DB_USER: "${STAGING_DB_USER:?Set STAGING_DB_USER in .env}"
      STAGING_DB_PASSWORD: "${STAGING_DB_PASSWORD:?Set STAGING_DB_PASSWORD in .env}"

    command: ["--config", "/config/dbhub.toml"]

    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:8080/healthz || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 3
```

> [!TIP]
> **Zero-downtime token rotation & blocking Workbench/query logs:**
> - `DBHUB_AUTH_TOKEN` accepts a comma-separated list (e.g., `token_old,token_new`). Add the new token, redeploy, update clients, then remove the old token. Keep in mind this is a flat shared-secret check—for per-user identity and audit trails, front DBHub with an MCP-compliant OAuth 2.0 gateway (covered in the AWS section below).
> - In HTTP mode, DBHub always serves the Workbench UI (`/`), `/api/sources`, and `/api/requests` (recent query history, which can expose sensitive `WHERE` literals) behind the same bearer token, with no CLI flag to disable them. Configure your reverse proxy (Caddy/nginx/ALB) to forward **only `POST /mcp`** (keeping `/healthz` internal) and return `403`/`404` for `/` and `/api/*`.

### Smoke-Test Before Wiring Up Claude Code

Always test the container directly with `curl` first so you separate container/network issues from Claude Code config issues:

```bash
# 1. Health check (/healthz is intentionally exempt from auth and shallow—does not query the DB)
curl -sf http://127.0.0.1:8080/healthz

# 2. Verify unauthenticated requests are rejected (expect 401; 200 here means auth is NOT active!)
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

For teams already on AWS, the cleanest and safest way to run DBHub is on **Amazon ECS on Fargate** inside **private VPC subnets**, connecting to a dedicated **Amazon RDS / Aurora Read Replica** using **native AWS RDS IAM authentication** (zero static database passwords!).

This aligns directly with [AWS's Guidance for Deploying MCP Servers on AWS](https://docs.aws.amazon.com/solutions/deploying-model-context-protocol-servers-on-aws/) (containerized Fargate in private subnets, ECR images, Secrets Manager, CloudWatch Logs, ALB + WAF, and an MCP-compliant Cognito OAuth 2.0 gateway).

### Choosing Your AWS Access Pattern

Pick the pattern that fits your team size and compliance requirements:

| Pattern | How Engineers Connect | Inbound Auth | Best For |
| :--- | :--- | :--- | :--- |
| **Pattern 1: Private Fargate + Cloud Map + SSM Port Forwarding** | `aws ssm start-session` via a private SSM jump host to Cloud Map DNS (`:8080` → local `127.0.0.1:8080`) | AWS IAM (SSM) + `DBHUB_AUTH_TOKEN` | Small/medium engineering teams; **zero public endpoints, zero ALB/VPN setup** (requires a tiny patched SSM EC2 jump host) |
| **Pattern 2: Internal ALB + Client VPN / Tailscale** | HTTPS to `dbhub.internal.corp` over VPN | `DBHUB_AUTH_TOKEN` or MCP-compliant OAuth 2.0 gateway | Teams already on AWS Client VPN or Tailscale |
| **Pattern 3: AWS Solutions Reference (CloudFront/ALB + WAF + MCP Auth Service / AgentCore Gateway)** | HTTPS to `mcp.corp.com` with MCP OAuth 2.0/2.1 login | Amazon Cognito OAuth 2.0 (RFC 9728 / JWT) + AWS WAF rate limiting | Multi-team / enterprise rollouts needing per-user identity & audit trails |

```mermaid
flowchart LR
    subgraph Dev["Engineer Laptop"]
        CC["Claude Code"]
    end

    subgraph AWS["AWS VPC (Private Subnets Only)"]
        subgraph Access["Access Layer (Pick Pattern 1, 2, or 3)"]
            SSM["SSM Session Manager / Internal ALB + WAF + MCP OAuth Gateway"]
        end
        subgraph Compute["ECS Fargate (Multi-AZ)"]
            DBH["DBHub Container (ECR Image >=2.1.0, Non-Root, Stateless HTTP)"]
        end
        subgraph Data["Data Layer"]
            RDS["Dedicated RDS / Aurora Read Replica (IAM Auth + TLS)"]
        end
        IAM["ECS Task IAM Role (rds-db:connect)"]
        SM["AWS Secrets Manager (DBHUB_AUTH_TOKEN)"]
        CW["CloudWatch Logs (KMS + Retention Policy)"]
    end

    CC -->|"Encrypted Tunnel or HTTPS"| SSM
    SSM -->|"HTTP :8080 (POST /mcp only)"| DBH
    DBH -->|"15m IAM Token + SSL verify-full"| RDS
    IAM -.->|"Short-lived creds"| DBH
    SM -.->|"Injected at start"| DBH
    DBH -.->|"Structured logs"| CW
```

---

### Step 6.1: Enable Passwordless RDS IAM Auth

1. Enable **IAM DB authentication** on your dedicated RDS / Aurora Read Replica.
2. Create the read-only IAM user in PostgreSQL:

```sql
CREATE USER claude_mcp_ro WITH LOGIN;
GRANT rds_iam TO claude_mcp_ro;

REVOKE CREATE ON SCHEMA public FROM PUBLIC;
REVOKE TEMP ON DATABASE app_db FROM PUBLIC;

GRANT CONNECT ON DATABASE app_db TO claude_mcp_ro;
GRANT USAGE ON SCHEMA public TO claude_mcp_ro;
GRANT SELECT ON TABLE public.orders, public.products TO claude_mcp_ro;

-- Defense-in-depth session defaults (true write barrier is omitting write grants + read replica)
ALTER ROLE claude_mcp_ro SET default_transaction_read_only = on;
ALTER ROLE claude_mcp_ro SET statement_timeout = '15s';
ALTER ROLE claude_mcp_ro SET idle_in_transaction_session_timeout = '30s';
```

*(For MySQL/MariaDB on RDS, use `CREATE USER 'claude_mcp_ro' IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS';` and grant `SELECT` on specific tables. Note that DBHub refreshes MySQL/MariaDB IAM pools before the 15-minute token expires by briefly opening a second pool before closing the old one, so size `max_user_connections` / RDS connection headroom for at least `2 × pool_max_connections × task_count`.)*

---

### Step 6.2: Build a Custom ECR Image (Pinned DBHub + Verified RDS CA Bundle + `dbhub.toml`)

Baking the Amazon RDS CA bundle and non-sensitive `dbhub.aws.toml` into an immutable image in **Amazon ECR** keeps ECS Fargate deployments simple, reproducible, and compatible with `readonlyRootFilesystem`.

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
sslrootcert = "/certs/rds-ca-bundle.pem" # PostgreSQL only; omit for MySQL/MariaDB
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

Download and verify the regional AWS RDS CA bundle once (e.g., into `certs/rds-us-east-1-bundle.pem` in your repo, checking its SHA-256 and tracking AWS CA rotation notices) instead of using an unverified `ADD https://...` during `docker build`:

```bash
curl -fsSL https://truststore.pki.rds.amazonaws.com/us-east-1/us-east-1-bundle.pem \
  -o certs/rds-us-east-1-bundle.pem
sha256sum certs/rds-us-east-1-bundle.pem
```

**`Dockerfile`:**

```dockerfile
# Pin to DBHub >= 2.1.0 (ideally by immutable @sha256:... digest)
FROM bytebase/dbhub:2.1.0

# Copy vendored, checksum-verified AWS RDS regional CA bundle
COPY --chmod=0444 certs/rds-us-east-1-bundle.pem /certs/rds-ca-bundle.pem

# Copy non-sensitive TOML config (no secrets inside!)
COPY --chmod=0444 dbhub.aws.toml /config/dbhub.aws.toml

# Required for MySQL/MariaDB RDS with verify-full (Node reads NODE_EXTRA_CA_CERTS)
ENV NODE_EXTRA_CA_CERTS=/certs/rds-ca-bundle.pem

# Drop root privileges (upstream bytebase/dbhub image has no USER directive)
USER node

# Keep upstream ENTRYPOINT ["node", "dist/index.js"] — do NOT override with ["dbhub"]
ENTRYPOINT ["node", "dist/index.js"]
CMD ["--transport", "http", "--port", "8080", "--host", "0.0.0.0", "--config", "/config/dbhub.aws.toml"]
```

Build and push to your private **Amazon ECR** repository (with ECR image scanning and immutable image tags enabled).

---

### Step 6.3: IAM Roles & Secrets Manager

Keep **Task Execution Role** (used by ECS to pull the image and fetch secrets) separate from **Task Role** (used by the running DBHub process to connect to RDS):

1. **Store `DBHUB_AUTH_TOKEN` in AWS Secrets Manager** (e.g., `prod/dbhub/auth-token`, encrypted with a KMS CMK).
   - If you create a **JSON key-value secret** (the AWS Console default, e.g. `{"DBHUB_AUTH_TOKEN":"..."}`), you **must** append `:DBHUB_AUTH_TOKEN::` to `valueFrom` in the ECS Task Definition—otherwise ECS injects the raw JSON object string as the bearer token. (Alternatively, store it as a **Plaintext** secret and reference the bare ARN.)
2. **ECS Task Role policy** — least privilege to connect *only* as `claude_mcp_ro` to one specific RDS or Aurora resource ID:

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

> [!NOTE]
> **RDS vs. Aurora resource IDs:** Standard RDS instances (and each RDS Read Replica, which has its own `DbiResourceId` distinct from the primary) use `db-<DbiResourceId>` (`aws rds describe-db-instances --query 'DBInstances[*].DbiResourceId'`). **Aurora** clusters use `cluster-<DbClusterResourceId>` (`aws rds describe-db-clusters --query 'DBClusters[*].DbClusterResourceId'`). Using the wrong prefix causes `PAM authentication failed` errors.

3. **ECS Task Execution Role** — standard `AmazonECSTaskExecutionRolePolicy` plus `secretsmanager:GetSecretValue` (and `kms:Decrypt` if using a CMK) scoped strictly to `arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/dbhub/auth-token-*`.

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
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/internal/dbhub:2.1.0",
      "essential": true,
      "user": "1000:1000",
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
        { "name": "DBHUB_ALLOWED_HOSTS", "value": "dbhub.internal.example.com" }
      ],
      "secrets": [
        {
          "name": "DBHUB_AUTH_TOKEN",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/dbhub/auth-token:DBHUB_AUTH_TOKEN::"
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

*(Notes: DBHub automatically allows loopback (`localhost`/`127.0.0.1`) and the container's own private IP on `0.0.0.0` bind, so ALB health checks and SSM loopback tunnels work without listing `localhost,127.0.0.1` in `DBHUB_ALLOWED_HOSTS`. If you store `prod/dbhub/auth-token` as Plaintext rather than JSON, drop `:DBHUB_AUTH_TOKEN::` from `valueFrom`. If a driver ever needs scratch space under `readonlyRootFilesystem: true`, attach an ephemeral Fargate volume mounted at `/tmp`.)*

### Step 6.5: VPC Security Groups & Networking

- Deploy the ECS service across **at least two private subnets** (multi-AZ) with `assignPublicIp: DISABLED`.
- **`sg-rds` (Dedicated RDS Read Replica)**: Inbound TCP `5432` **only** from `sg-dbhub`.
- **`sg-dbhub` (ECS Fargate)**:
  - Inbound TCP `8080` **only** from `sg-alb` (Pattern 2/3) or `sg-bastion` (Pattern 1 SSM jump host).
  - Outbound TCP `5432` to `sg-rds`.
  - Outbound TCP `443` to a NAT Gateway **or** VPC Endpoints:
    - **Interface Endpoints:** `ecr.api`, `ecr.dkr`, `secretsmanager`, `logs` *(add `sts` only if your Task Role assumes another role; RDS IAM token signing happens locally using ECS task metadata credentials)*.
    - **Gateway Endpoint (required for ECR pulls without NAT):** `com.amazonaws.<region>.s3` attached to the private subnet route tables, with outbound TCP `443` allowed from `sg-dbhub` to the S3 managed prefix list. Without the S3 Gateway Endpoint, Fargate image layer downloads fail with `CannotPullContainerError`.
- **CloudWatch Log Group `/ecs/dbhub-mcp`**: Enable **KMS encryption**, set an explicit retention policy (e.g., 30 or 90 days), and note that RDS query logs and DBHub's `/api/requests` history can capture PII from SQL `WHERE` literals—restrict read access accordingly.

---

### Step 6.6: Connecting Developers from Claude Code (AWS Patterns)

#### Pattern 1: Zero-Public-Surface Access via AWS SSM Session Manager + Cloud Map

Register the ECS service with **AWS Cloud Map / ECS Service Discovery** (e.g., `dbhub.service.internal`) so engineers don't have to chase ephemeral Fargate task IPs after deployments, and include `dbhub.service.internal` in `DBHUB_ALLOWED_HOSTS`. Using a minimal private SSM-managed jump host (no public IP, no SSH port `22`, no SSH keys) in the VPC, any engineer with AWS SSO credentials can tunnel straight to the service:

```bash
# 1. Authenticate with AWS SSO
aws sso login --profile eng-readonly

# 2. Forward local port 8080 to the ECS service's private Cloud Map DNS via SSM
aws ssm start-session \
  --profile eng-readonly \
  --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["dbhub.service.internal"],"portNumber":["8080"],"localPortNumber":["8080"]}'
```

Then point Claude Code at `http://127.0.0.1:8080/mcp` (see Step 7). *(If you already operate an Internal ALB on `:443` or `:8080`, you can target the Internal ALB hostname instead.)*

#### Pattern 2 & 3: Internal ALB / CloudFront + AWS WAF + MCP-Compliant Cognito OAuth

When scaling beyond a small team, follow the [AWS Solutions MCP Guidance](https://docs.aws.amazon.com/solutions/deploying-model-context-protocol-servers-on-aws/):

- **Block Workbench & API routes at the ALB:** Configure ALB listener rules to forward **only `POST /mcp`** to the DBHub target group (keeping `GET /healthz` for the target group health check only) and return `403`/`404` for `/` and `/api/*`. Otherwise, any valid bearer token can read recent queries via `GET /api/requests` or open the Workbench UI.
- **Per-user OAuth 2.0 (do NOT use native ALB Cognito cookie auth):** Native ALB `authenticate-cognito` / `authenticate-oidc` rules rely on browser `302` redirects and session cookies (`AWSELBAuthSessionCookie`), which **break Claude Code's HTTP MCP client**. Instead, place an **MCP-compliant OAuth 2.0/2.1 gateway** (such as the AWS Solutions **MCP Auth Service (MAS)** or **Amazon Bedrock AgentCore Gateway**) in front of DBHub to serve RFC 9728 metadata (`/.well-known/oauth-protected-resource`), validate Cognito JWTs, log per-user identity, and forward authenticated requests to DBHub.
- **AWS WAF & Header-Based Rate Limiting (watch for legacy-fallback bypass!):** AI agents can loop and burst tool calls much faster than humans, so attach an **AWS WAF** Web ACL with rate-based rules. While MCP `2026-07-28` clients send `Mcp-Method` and `Mcp-Name` HTTP headers, DBHub also accepts **2025-era legacy stateless requests without those headers**. Any WAF rule keyed on `Mcp-Name: execute_sql` is trivially bypassed unless the WAF **also blocks `/mcp` requests missing `MCP-Protocol-Version: 2026-07-28` and `Mcp-Method`**. Treat `dbhub.toml`—not WAF—as your authoritative tool allow-list.

---

## 7. Connect Claude Code Securely

### Via Shared Project `.mcp.json` (Recommended — Safe to Commit)

Commit `.mcp.json` at the repo root using `${DBHUB_AUTH_TOKEN}` expansion so every engineer gets the exact same server configuration without storing plaintext tokens on disk or in Git:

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

Each engineer exports `DBHUB_AUTH_TOKEN` in their shell (via 1Password CLI, `aws secretsmanager`, or `direnv`) before launching Claude Code.

> [!NOTE]
> - **If using Pattern 3 (MCP OAuth 2.0 gateway):** Omit the `headers` block completely (`"type"` and `"url"` only). If a static `Authorization` header is configured, Claude Code skips OAuth discovery/login and fails if the header is rejected.
> - **If using Pattern 1 (SSM port forwarding):** Replace `url` with `http://127.0.0.1:8080/mcp`.

### Via CLI (Single-Quoted Variable Only)

If you prefer registering via CLI instead of `.mcp.json`, **always use single quotes** around `${DBHUB_AUTH_TOKEN}` so your shell does not expand the token beforehand—double quotes write the literal plaintext secret into `~/.claude.json` (which `claude mcp get` prints back) and expose it in shell history and process listings:

```bash
# Single quotes preserve ${DBHUB_AUTH_TOKEN} for runtime expansion (add --scope project to write .mcp.json)
claude mcp add --transport http dbhub https://dbhub.internal.example.com/mcp \
  --header 'Authorization: Bearer ${DBHUB_AUTH_TOKEN}'
```

Verify the connection:

```bash
claude mcp list
```

Inside Claude Code, run `/mcp` to confirm `dbhub` is connected and exposes **only** the tools defined in `dbhub.toml`. *(Note: Claude Code caps MCP tool outputs at 25,000 tokens by default—configurable via `MAX_MCP_OUTPUT_TOKENS`—which pairs well with `max_rows = 200` in `dbhub.toml`.)*

> [!WARNING]
> **Prompt Injection ("The Lethal Trifecta"):** Even with a read-only database user, if Claude Code processes untrusted external content (support tickets, user-submitted issues, third-party PRs) in the same session where it has access to private DB tables *and* an outbound tool (Slack, GitHub, curl), prompt injection can exfiltrate query results. Keep DBHub enabled only in trusted debugging sessions, restrict the DB role to non-sensitive tables/views, and keep tool approval prompts on.

---

## 8. Team Pre-Flight Security Checklist

Before rolling out DBHub to the engineering team, verify every item:

- [ ] **Read-only DB role on a dedicated AI/analytics read replica**: Least-privilege `SELECT` grants on approved tables/views only; `PUBLIC` `CREATE`/`TEMP` privileges revoked; `default_transaction_read_only = on`, `statement_timeout`, and `idle_in_transaction_session_timeout` set as defaults.
- [ ] **Minimum DBHub version `>= 2.1.0` & TOML guardrails**: `readonly = true`, `max_rows`, `query_timeout`, non-reserved `${VAR}` names, and explicit `[[tools]]` allow-list in `dbhub.toml`.
- [ ] **Zero static DB passwords on AWS**: `aws_iam_auth = true` with ECS Task Role scoped to the exact `rds-db:connect` ARN (`db-<DbiResourceId>` for RDS/replicas or `cluster-<DbClusterResourceId>` for Aurora); MySQL/MariaDB pool headroom sized for `2×` during IAM token refresh.
- [ ] **Verified TLS end-to-end**: `sslmode = "verify-full"` with a vendored, checksum-verified RDS CA bundle (`sslrootcert` for Postgres only; `NODE_EXTRA_CA_CERTS` for MySQL/MariaDB), plus HTTPS or SSM tunnel between Claude Code and DBHub.
- [ ] **No public exposure & Workbench blocked**: DBHub runs in private VPC subnets (with an **S3 Gateway Endpoint** if pulling from ECR without NAT) or bound to `127.0.0.1` locally; reverse proxy/ALB forwards **only `POST /mcp`** and blocks `/` and `/api/*` (Workbench & `/api/requests`).
- [ ] **Inbound auth, OAuth & WAF hardening**: `DBHUB_AUTH_TOKEN` (Secrets Manager with KMS + matching Plaintext/JSON-key `valueFrom`) and `DBHUB_ALLOWED_HOSTS` configured; multi-team rollouts use an **MCP-compliant OAuth 2.0 gateway** (not native ALB cookie auth), and any header-based WAF rule also rejects `/mcp` requests missing `MCP-Protocol-Version: 2026-07-28`.
- [ ] **Hardened, non-root, pinned container**: Pinned `bytebase/dbhub:2.1.0` (or `@sha256:...` digest) in private ECR, `USER node` (`1000:1000`), upstream `ENTRYPOINT ["node", "dist/index.js"]`, `readonlyRootFilesystem: true`, `cap_drop: [ALL]`, no secrets in CLI args or `~/.claude.json`.
- [ ] **Audit, PII governance & cleanup**: KMS-encrypted CloudWatch Logs with retention enabled, restricted access to RDS query logs (which can contain PII `WHERE` literals), and all engineers have removed old local `npx` DBHub configs.

---

## References

- [Guidance for Deploying Model Context Protocol Servers on AWS](https://docs.aws.amazon.com/solutions/deploying-model-context-protocol-servers-on-aws/) — AWS Solutions Library reference architecture (ECS Fargate, ECR, Secrets Manager, CloudWatch, ALB, WAF, Cognito OAuth)
- [DBHub Installation & Configuration Docs](https://dbhub.ai/installation) — Official DBHub Docker, TOML, Read-Only Mode, and RDS IAM auth documentation
- [Claude Code MCP Documentation](https://code.claude.com/docs/en/mcp) — `claude mcp add`, `.mcp.json` env expansion, and workspace trust
- [MCP Server Hosting: Where to Actually Run Them (TrueFoundry)](https://www.truefoundry.com/blog/mcp-server-hosting) — Local `stdio` vs. remote HTTP trade-offs, two-way auth, and retiring local copies
- [How to Host an MCP Server: Options Compared (Scalar)](https://scalar.com/learn/mcp/host-mcp-server) — Stateless MCP `2026-07-28` Streamable HTTP, `Host`/`Origin` validation, and launch checklist
- [Data Leakage Risks with DBHub MCP Servers (UpGuard)](https://www.upguard.com/labs/research/data-leakage-risks-with-dbhub-mcp-servers) — Real-world security findings on misconfigured DBHub instances
