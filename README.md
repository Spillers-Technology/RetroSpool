# retrospool
<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/d3fcd073-db2c-4146-bc3a-f557933b1c43" />

**Your AS/400 reports, as PDFs, over the web.** — [site](https://spillers-technology.github.io/RetroSpool/)

Retrospool captures spool files directly from IBM i (AS/400) output queues — no
printer-session emulation, no TN5250E, no Windows box running an ACS session — and
turns them into PDFs you can pull down or ship to S3 / SFTP / FTPS.

The old world: business reports land in an IBM i **output queue** (`OUTQ`), and a
laptop running a HOD-configured printer session "claims" a device to drain them.
Retrospool replaces that with a headless web service: the host queues spool files in
`*READY` whether or not any device is online, so the service just **polls the queue
via [JTOpen](https://github.com/IBM/JTOpen)**, reads the bytes, and takes it from there.

## Get started

For v0.3.1, start with the [Java 21 ZIP](https://github.com/Spillers-Technology/RetroSpool/releases/tag/v0.3.1)
and [JAR instructions](QUICKSTART.md#option-2--run-the-jar). The Docker path
below needs the versioned image. If the registry cannot provide it, follow
the [local image build instructions](QUICKSTART.md#local-image-build) first.

```bash
mkdir retrospool && cd retrospool
curl -fsSLO https://raw.githubusercontent.com/Spillers-Technology/RetroSpool/v0.3.1/quickstart/docker-compose.yml
docker compose up -d
curl http://localhost:8080/api/health
```

That pulls the app from **[ghcr.io/spillers-technology/retrospool](https://github.com/Spillers-Technology/RetroSpool/pkgs/container/retrospool)**
and starts the full stack. Prefer a plain jar (bring your own Java 21)? Every
[release](https://github.com/Spillers-Technology/RetroSpool/releases) ships a zip with
a SHA-256 checksum. **[QUICKSTART.md](QUICKSTART.md)** walks through both paths.

Or, for those who like to live dangerously:

```bash
curl -fsSL https://raw.githubusercontent.com/Spillers-Technology/RetroSpool/main/quickstart/get.sh | bash
```

## What it does

```
IBM i OUTQ ─▶ poll (JTOpen) ─▶ sniff format ─▶ split concatenated PCL ─▶ store original
             [poller: planned]                                          └▶ render PCL→PDF
                                                                           (GhostPDL sidecar)
                                                    └▶ export fan-out: S3 / SFTP / FTPS
                                                       [planned]
```

The **middle band** — sniff → split → store → render → dedup, plus S3/MinIO landing
storage — is built and verified end-to-end. The authenticated **admin console** now
puts tenant, submission-review, capture, and connection-test workflows over that core.
The **public HOD/WS submission intake** now lets a company upload its ACS/HOD session
file, review the parsed connection, and submit it for approval. The **queue poller** that
feeds the pipeline and the **export fan-out** that drains it remain planned (see
[Status](#status)).

## See it work

Retrospool now includes a React operator console for the authenticated admin surface:
dashboard counts, submission review and approval, tenant detail, tenant-scoped capture
downloads, and ephemeral IBM i connection tests. These views come from the real
production bundle through the repeatable
[`capture-product-media.mjs`](docs/scripts/capture-product-media.mjs) browser harness;
the `.example` hosts and report details are deterministic demo data.

| Operator dashboard | Submission approval gate |
|---|---|
| ![Retrospool operator dashboard](site/assets/admin-dashboard.png) | ![Expanded pending submission with approve and reject actions](site/assets/admin-submissions.png) |

| Tenant-scoped captures | Ephemeral Test Connection |
|---|---|
| ![Capture browser with original and PDF downloads](site/assets/admin-captures.png) | ![Successful IBM i TLS sign-on test](site/assets/admin-test-connection.png) |

- **Format detection** — spool files are `DEVTYPE(*USERASCII)` opaque byte streams:
  PCL, PDF, plain text, or mystery bytes. Sniffed from the first 16 bytes.
- **PCL splitting** — concatenated reports are split on `ESC E` printer resets,
  guarded by a preceding form feed to dodge false positives inside binary sections.
- **PCL→PDF rendering** — via GhostPDL (`gpcl6`) running as an isolated sidecar
  container behind a tiny HTTP shim. The AGPL renderer never touches the JVM
  classpath (a Gradle `licenseGate` task enforces that on every build). The original
  `.pcl` is always kept alongside the rendered `.pdf`.
- **Text→PDF** — PDFBox, Courier, portrait/landscape auto-selected by line width.
- **Multi-tenant** — one tenant per company; every query is tenant-scoped, dedup is
  within-tenant only, and a reflection test gate fails the build if a repository
  query forgets its `tenantId`.
- **Idempotent capture** — `unique(tenant_id, sha256, segment_index)` makes restarts
  and re-polls safe by construction.
- **Operator console** — one authenticated workspace to review existing submissions,
  inspect tenant configuration and audit history, browse captures, and open original or
  rendered-PDF artifacts.
- **Authentik boundary** — production authentication terminates at an Authentik
  forward-auth outpost; Retrospool consumes the identity headers it injects (D-022).

## Stack

Spring Boot 3 / Java 21 (Temurin) · JTOpen · PostgreSQL 16 + Flyway · PDFBox ·
AWS SDK v2 (S3 landing store) · GhostPDL (sidecar container only) · Docker end-to-end
(the dev machine needs no JDK) · React 18 + Vite + TypeScript + TanStack Query +
Tailwind. The SFTP/FTPS libraries are declared, but the poller and export executors are
not yet wired — see Status.

## Admin authentication

In production, put Retrospool behind an **Authentik forward-auth outpost**. The outpost
authenticates the browser and injects `X-authentik-username`, `X-authentik-email`,
`X-authentik-name`, and `X-authentik-groups`; the app does not perform a second OIDC
redirect. Health probes and the low-trust `POST /api/connection/test` endpoint remain
anonymous; every admin API requires that identity and returns `401` without it. The
application service must not be reachable around the outpost, and the proxy must strip
any client-supplied identity headers before setting its own. Authentik policy is the
admin-authorization gate. Authenticated mutations also require Spring's cookie-backed
CSRF token (`XSRF-TOKEN` echoed as `X-XSRF-TOKEN`), while the server remains stateless
(D-022).

For local development only, start the jar with
`--retrospool.admin.dev-user=local-admin` to synthesize an operator identity when no
forwarded headers are present. Never enable that setting in production.

## Build it yourself

```bash
# local dependencies: Postgres 16, MinIO, and the PCL render sidecar
docker compose up -d

# build the SPA into Spring's static resources
docker run --rm -v "$PWD:/app" -w /app/frontend node:22-alpine \
  sh -c 'npm ci && npm run build'
mkdir -p src/main/resources/static
cp -R frontend/dist/. src/main/resources/static/

# build + unit tests + license gate (containerized Gradle)
docker run --rm -v "$PWD:/app" -w /app -v spool-gradle-cache:/home/gradle/.gradle \
  gradle:8.10.2-jdk21 gradle build --no-daemon

# run
java -jar build/libs/retrospool-0.3.1.jar
```

Integration tests (Testcontainers: real Postgres, MinIO, and the actual gpcl6
sidecar built from source) run via `gradle integrationTest` — see
[docs/decisions.md](docs/decisions.md) D-017 for the docker-in-docker invocation.

## Docs

Architecture, data model, the phased plan, and an append-only decision log live in
[docs/](docs/). Start with [docs/architecture.md](docs/architecture.md).

<a id="status"></a>

## Status

**v0.3.1 — pre-1.0.** Both ingestion *edges* now exist in the app: companies self-serve
onboard through the public HOD/WS intake, and operators approve them into active tenants.
The **queue poller** and **export execution** remain the last planned pieces — both gated
on a live IBM i host (D-011), which is also what 1.0.0 waits on.

| Capability | State |
|---|---|
| JTOpen connection layer + Test Connection endpoint | **shipped** (mechanism wired & unit-tested; live signon awaits operator host/creds) |
| Persistence model (Flyway V1–V4, tenant-scoped repos, secrets, isolation gate) | **shipped** |
| Capture pipeline (sniff → split → store → PCL→PDF render → dedup) + S3 landing store | **shipped** (end-to-end tested vs real Postgres/MinIO/GhostPDL) |
| Authenticated admin APIs (identity/stats, submission review, tenants, captures/download) | **shipped** |
| React admin console (dashboard, review queue, tenants, captures, Test Connection) | **shipped** |
| Public HOD/WS import + submission intake + `/submit` page | **shipped** (v0.2.0) |
| Encrypted secret store (submitter-entered passwords, write-only) | **shipped** (v0.2.0) |
| Approval → destination/secret promotion | **shipped** (v0.2.0) |
| Create, edit, pause and enable tenant export destinations | **shipped** (v0.3.0) |
| Queue poller (scheduled `*READY` drain + watermark) | planned |
| Export execution (S3 / SFTP / FTPS fan-out + retry) | planned |
