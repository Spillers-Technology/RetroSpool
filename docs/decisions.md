# Decision Log

> Append-only. To change a decision, add a new entry that **supersedes** the old one
> (note it in both). Don't rewrite history. See [CONTRIBUTING.md](../CONTRIBUTING.md).

Format: `### D-NNN — Title` · **Status** · **Date** · context / decision / why.

---

### D-001 — No printer-session / TN5250E emulation
**Accepted** · 2026-06-27
The host queues spool files in `*READY` regardless of whether a device/session is online
(confirmed in operations). JTOpen reading `OutputQueue` directly does the same job with
no Telnet negotiation, device-name juggling, port 992, or live SCS decoding.

### D-002 — No Oracle JDK / GraalVM Enterprise / AGPL-linked libraries
**Accepted** · 2026-06-27
Production licenses limited to Apache-2.0, MIT, BSD, EPL, MPL, GPL-with-Classpath-Exception,
plus IBM Public License (JTOpen) and PostgreSQL License. JDK = **Eclipse Temurin 21 LTS**.
MinIO is used only as an external service over the S3 API (AGPL, never linked).
Enforced as a dependency/CI test gate, not just prose.

### D-003 — No PCL rendering in this service
**Superseded by D-018** · 2026-06-27
No Ghostscript / GhostPDL / PCL library. PCL is detected, split on logical boundaries, and
stored as `.pcl`. `PclConverter` is a deliberate **no-op stub** marking the seam.
PCL→PDF is handled downstream by the operator.
*(2026-07-02: operator brought rendering in scope — "pull down spooled PDFs" is the
product. See D-018 for how it's done without violating D-002.)*

### D-004 — S3 and (S)FTP export destinations, per tenant, multiple allowed
**Accepted** · 2026-06-27
Each capture is queued to every enabled destination on its tenant. Retry with exponential
backoff in `export_attempt`, max 5 attempts then FAILED + surfaced in UI.

### D-005 — Stack
**Accepted** · 2026-06-27
Spring Boot 3.x + JTOpen (jt400) backend; React 18 + Vite + TypeScript + TanStack Query +
Tailwind frontend; PostgreSQL 16; PDFBox 3.x for text→PDF; AWS SDK v2 for S3; Apache MINA
SSHD for SFTP (preferred over JSch); Apache Commons Net for FTPS.

### D-006 — Build tool: Gradle (Kotlin DSL)
**Accepted** · 2026-06-27
`build.gradle.kts`. Single-module Spring Boot app (the handoff "module layout" is a
package layout, not Gradle subprojects).

### D-007 — Two-surface model: submission (landing) vs admin (credentialed)
**Accepted** · 2026-06-27
The HOD importer is a **standalone, low-trust submission page** (no credentialed access):
upload `.ws` → draft → add SFTP + IBM i passwords → Test Connection → submit. Submission
creates a **pending `submission`**, not a tenant. The **credentialed (OIDC) admin** reviews
and **approves**, promoting to an active tenant. Nothing auto-activates — approval is the
mandatory human-review gate.
*Why:* internal companies with isolated data; prod team needs one place to manage many
companies while keeping submission intake separate from privileged management.

### D-008 — Tenant isolation is mandatory and within-tenant dedup only
**Accepted** · 2026-06-27 · supersedes the implicit "within-tenant" note in the handoff
Each queue holds a different company's data. Every read/write is scoped by `tenant_id`;
no cross-company reads. Capture dedup is **within-tenant only** via
`unique(tenant_id, sha256, logical_segment_index)` — identical bytes for two companies are
two distinct captures. Audit and secrets are per-tenant. Enforced as a test/CI gate.
*Why:* "don't cross the streams" — company data must not commingle.

### D-009 — Retention resolved per output queue with tenant fallback
**Accepted** · 2026-06-27
`tenant_output_queue.retention_policy` is a nullable override of `tenant.retention_policy`.
Default `HOLD` until the pipeline is trusted. Gives per-company/per-queue control while
keeping a sane tenant default.

### D-010 — SFTP uses password auth, collected at submission
**Accepted** · 2026-06-27
SFTP destinations authenticate with a **password** entered by the submitter during HOD
submission, associated at the same time, and carried through approval into the ingestion
pipeline as a write-only `secret_ref`. (Host key fingerprint still pinned; no auto-accept.)

### D-011 — v0.0.1 = connection mechanism + Test Connection, live-green gated on creds
**Accepted** · 2026-06-27
No practical IBM i emulator exists and the operator has no host/creds/truststore yet. v0.0.1
ships the full connection mechanism and a one-click Test Connection wired end-to-end; the
live signon goes green (or yields the exact SSL/truststore error) the moment creds arrive —
which is the milestone-one validation, gated on inputs outside our control.

### D-012 — Secrets are write-only at the boundary
**Accepted** · 2026-06-27
The UI shows `•••• (set)` with a Replace action and never reads secret values back.
`SecretResolver` is env-var-backed first; Vault (MPL) deferred as an additive impl.

### D-013 — SSL signon uses SecureAS400, not AS400.setUseSSL
**Accepted** · 2026-06-27 · corrects the handoff snippet
The handoff pseudo-code called `system.setUseSSL(true)`. That method does **not exist** in
jt400 21.0.6 (verified via `javap`). SSL is requested by instantiating the `SecureAS400`
subclass, which negotiates TLS through the standard JSSE truststore. `As400Factory` therefore
returns `SecureAS400` when `useSsl` is true and plain `AS400` otherwise; both still get
`GuiAvailable=false` and `MustUseSockets=true`. The shared truststore is applied by
`TruststoreLoader` via `javax.net.ssl.*` system properties.

### D-014 — Build/test/run via Docker (no host JDK)
**Accepted** · 2026-06-27
The dev workstation has no JDK and the target is Linux anyway, so the build runs in the
`gradle:8.10.2-jdk21` (Temurin) image and the app runs on `eclipse-temurin:21-jre`.
Pinned versions: Spring Boot 3.4.1, jt400 21.0.6, AWS SDK v2 BOM 2.29.45, PDFBox 3.0.3,
Apache MINA SSHD 2.14.0, Commons Net 3.11.1. See CONTRIBUTING.md "Build & run".

### D-015 — v0.0.1 verified end-to-end (mechanism, host-green still pending creds)
**Accepted** · 2026-06-27
Smoke test passed: app boots, connects to Postgres 16, Flyway applies all tables;
`/api/health` + `/actuator/health` UP; `POST /api/connection/test` against an unreachable
host returns `CONNECTIVITY_ERROR` (the JTOpen signon path executes). A real `OK` still awaits
operator host/creds/truststore (per D-011), which is the only thing gating live validation.

### D-016 — Landing object-store key scheme
**Accepted** · 2026-07-02
`{tenantId}/{yyyy}/{MM}/{dd}/{captureId}-{segmentIndex}.{ext}` (UTC). Tenant-first prefix
keeps isolation visible at the storage layer; date partitions match the export key scheme's
shape. The rendered PDF sibling (D-018) lives at `{originalKey}.pdf`.

### D-017 — Integration tests are tagged; Docker socket mounted for the containerized build
**Accepted** · 2026-07-02
Testcontainers-backed tests carry JUnit `@Tag("integration")` and run via the separate
Gradle `integrationTest` task, so plain `gradle build` stays green without a Docker socket
(the D-014 build runs inside a container). The verified invocation (Docker Desktop, engine 29):
```bash
docker run --rm \
  -e DOCKER_HOST=unix:///var/run/docker.sock \
  -e TESTCONTAINERS_RYUK_DISABLED=true \
  -e TESTCONTAINERS_HOST_OVERRIDE=host.docker.internal \
  -v "$PWD:/app" -w /app -v spool-gradle-cache:/home/gradle/.gradle \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gradle:8.10.2-jdk21 gradle integrationTest --no-daemon --console=plain
```
Gotchas encoded in the build, learned the hard way:
- **Docker Engine 29+ rejects the legacy API requests** from the docker-java that
  Spring Boot 3.4.1's managed Testcontainers (1.20.4) ships. Fixed two ways in
  `build.gradle.kts`: `extra["testcontainers.version"] = "1.21.3"` (a `platform()` BOM
  does NOT win over Spring's dependency management) and
  `systemProperty("api.version", "1.44")` on the `integrationTest` task.
- Ryuk can't be reached from inside the build container → disabled for these runs;
  Testcontainers' JVM shutdown hook still stops the containers.
- `TESTCONTAINERS_HOST_OVERRIDE=host.docker.internal` is required for the test JVM to
  reach published container ports from inside the build container.
Testcontainers modules are MIT; the Postgres/MinIO images they run are external services
(consistent with D-002).

### D-018 — PCL→PDF rendering via a GhostPDL sidecar (supersedes D-003)
**Accepted** · 2026-07-02 · supersedes D-003
Rendering is in scope: the product is "ACS print session as a web service — spooled reports
show up as PDFs you can pull down." The only serious open-source PCL renderer is GhostPDL
(`gpcl6`), which is AGPL — banned from *linking* by D-002. Resolution mirrors the MinIO
precedent exactly: `render-sidecar/` builds unmodified upstream `gpcl6` from a pinned
release tarball behind a tiny stdlib-Python HTTP shim, deployed as a **separate container**
called over HTTP. GhostPDL never appears on the JVM classpath (enforced by the `licenseGate`
build task).
- Both artifacts kept per PCL capture: original `.pcl` (source of truth, re-renderable) and
  rendered `.pdf` at `{originalKey}.pdf` (`capture.rendered_storage_key`, V2 migration).
- A render failure **never** fails the capture: the `.pcl` lands with
  `render_status = FAILED` + `render_error`, retryable later (re-render endpoint deferred to
  the Phase 6 admin API). Dedup stays on original bytes only.

### D-019 — Renamed to Retrospool; employer/vendor branding purged for public release
**Accepted** · 2026-07-02
The project is going public on GitHub (with a Pages site) as a portfolio piece. Renamed
to **retrospool**: Java package `io.retrospool`, Gradle group `io.retrospool`, root
project/artifact `retrospool`, main class `RetrospoolApplication`. All former
employer/vendor branding and business-identifying terminology removed from
code, docs, fixtures, and test data — the domain is described generically (IBM i host,
company, business reports). Note: the V1 migration's header comment changed, so existing
local dev databases need `docker compose down -v` (Flyway checksum); Testcontainers DBs
are unaffected.
Git history was **restarted** for the public debut (pre-public commits contained the old
branding throughout). The evolution is preserved on purpose in two public artifacts:
[CHANGELOG.md](../CHANGELOG.md) and this decision log — append-only, including superseded
decisions.

### D-020 — Distribution: GHCR app image + CI-built zip; the sidecar ships as source only
**Accepted** · 2026-07-08
End users get two channels, both produced by the `release` workflow on every `v*` tag
(after unit tests + `licenseGate` pass):
- **`ghcr.io/spillers-technology/retrospool`** — the app container image (linux/amd64),
  tagged with the version and `latest`.
- **`retrospool-x.y.z.zip`** + `.sha256` — runnable fat jar, compose file,
  render-sidecar source, and docs, attached to the GitHub release.

The **render sidecar image is never published**. Distributing a `gpcl6` binary would
take on AGPL corresponding-source obligations and soften the D-018 posture for no real
gain; instead `quickstart/docker-compose.yml` builds it on the user's machine from the
pinned tag's `render-sidecar/` directory via a remote git build context — still a single
`docker compose up`, still build-from-source. The quickstart compose pins both the image
tag and the git ref; bumping them is part of the release checklist (CONTRIBUTING.md).

### D-021 — v0.1.0 delivers the credentialed admin console before public intake
**Accepted** · 2026-07-12
The first frontend delivery is the operator surface: a Vite/React 18/TypeScript SPA with
TanStack Query, React Router, and Tailwind, built into the Spring Boot artifact. It
provides dashboard statistics, submission review/approve/reject, tenant list/detail,
tenant-scoped capture browsing and original/PDF downloads, and an ephemeral IBM i Test
Connection form. Spring MVC forwards client-side routes to the SPA entry point.

The supporting v0.1.0 API exposes current identity, statistics, submission review,
tenant read views, and tenant-scoped capture downloads. Approval promotes an existing
pending submission to a tenant, carries its IBM i secret reference, and records an audit
event.

This does **not** declare the entire original Phase 6/6.5/7 scope complete. Public HOD
`.ws` parsing and submission creation, destination/secret promotion, destination editing,
the queue poller, and export fan-out remain planned. Shipping the operator workspace
first makes the already-delivered persistence and capture pipeline inspectable without
pretending that the ingestion edges exist.

### D-022 — Admin authentication trusts Authentik forward-auth headers at the ingress boundary
**Accepted** · 2026-07-12
Production OIDC is terminated once, by an Authentik forward-auth outpost. Retrospool does
not initiate a second OIDC authorization-code flow; a stateless pre-authentication filter
maps Authentik's `X-authentik-username`, `X-authentik-email`, `X-authentik-name`, and
`X-authentik-groups` assertions into the admin principal. Health endpoints and the
low-trust `POST /api/connection/test` route are anonymous; every admin API requires that
principal and returns a JSON `401` otherwise.

This makes the proxy boundary part of the security model. The application service must
not be directly reachable by untrusted clients, and the proxy must strip incoming
identity headers before setting its own. Authentik policy controls admission; the app
assigns its admin role to each identity the outpost admits. Static SPA assets remain
permitted at the Spring layer because the ingress/outpost is expected to gate the whole
admin address.

Stateless application authentication does not eliminate CSRF risk because the Authentik
outpost may authenticate the browser with its own cookie. Spring uses a cookie-backed
CSRF token for admin mutations: `XSRF-TOKEN` is readable by the same-origin SPA and must
be echoed as `X-XSRF-TOKEN`. The public Test Connection route is the sole mutation
excluded from CSRF enforcement.

Local development may set `retrospool.admin.dev-user` to synthesize an admin identity
when forwarded headers are absent. The default is blank, and production deployments
must never enable it.

### D-023 — Encrypted database secret store adds a *write* path (extends D-012)
**Accepted** · 2026-07-12 · additive to D-012
The public submission surface (D-007) must **collect** an IBM i (and optional SFTP)
password from an anonymous submitter and carry it forward as a write-only `secret_ref`
(D-010/D-012). But the only `SecretResolver` impl was env-var-backed and **read-only** —
there was no way to persist a runtime-entered secret. D-012 already anticipated
"additive later" backends (it named Vault); this is that step, chosen smaller than Vault:
- A `secret` table (V3 migration) stores each secret as an **AES-256-GCM** envelope
  (`nonce || ciphertext || tag`), meaningless without the key. Addressed as `db:<uuid>`.
- `SecretCipher` takes the key from `gateway.secrets.encryption-key` (a base64 32-byte
  key, or any passphrase, which is SHA-256'd). **Blank ⇒ the store is disabled** and the
  app still boots; only submitter-password intake is refused (with a clear 503) until a
  key is set. Env-var `secret_ref`s (D-012) keep resolving regardless.
- `CompositeSecretResolver` (`@Primary`) routes `db:` refs to the encrypted store and
  everything else to the env-var resolver, so the pipeline still injects one
  `SecretResolver`. Values remain write-only at every API (D-012): no endpoint returns
  them; only "set / not set" is exposed.

*Why not plaintext or env-only:* env-only can't accept a submitter's password at runtime;
plaintext-at-rest is a regression. GCM gives confidentiality **and** tamper detection at
rest, keeps the D-012 posture, and stays a single additive component. The `secret` table
is not tenant-scoped (secrets predate tenants, like `submission`), so it is registered as
an explicit exemption in the D-008 isolation gate.

### D-024 — Public submission intake: WS/HOD import + standalone page (completes Phase 6.5/7)
**Accepted** · 2026-07-12
D-021 shipped the credentialed admin review side but left the **public** half of the
two-surface model (D-007) planned. This delivers it:
- `WsHodParser` reads an IBM **Personal Communications `.ws`** (INI) or **Host On-Demand**
  session file (applet `<PARAM>`s or flat properties) into a normalized `ParsedDraft`
  (host, port, TLS posture, user, LU/device, CCSID, session type) with **warnings** rather
  than exceptions — the submitter reviews and completes it. Session files never carry the
  IBM i password (D-010), so the parser never looks for one.
- Two **anonymous, CSRF-exempt** routes on the low-trust surface (`io.retrospool.api`,
  same posture as `POST /api/connection/test`), matched **path-exact** so the admin
  `.../{id}/approve|reject` routes stay authenticated: `POST /api/submissions/parse`
  (upload → draft, nothing persisted) and `POST /api/submissions` (create a **pending**
  submission). Neither creates a tenant — approval remains the mandatory human gate.
- Submitter-entered passwords are persisted write-only via the D-023 store; the draft JSON
  and every response omit them. The optional SFTP destination is carried in the draft and,
  on approval, provisioned as an `export_destination` row with its secret ref — closing
  the "destination/secret promotion" item D-021 left open. Approval also carries `port`
  and `ccsid` onto the tenant.
- A **standalone** React page at `/submit`, switched in by path *before* the admin
  identity gate (`useMe`) runs, so it needs no Authentik identity. Upload → review/edit →
  Test Connection (ephemeral) → submit → confirmation.

This does **not** advance the poller or export execution (Phases 4–5), which remain gated
on live IBM i creds (D-011). 1.0.0 still awaits that first real host validation.

### D-025 — Destination management preserves tenant and delivery-history boundaries
**Accepted** · 2026-08-29
The authenticated tenant console now owns export-destination create/update,
enable/disable, and delete operations. Each destination-by-id lookup is a combined
`tenant_id + id` query; a real id under the wrong tenant path returns the same 404 as an
unknown id (D-008). SFTP/FTPS passwords are write-only: mutation DTOs accept plaintext,
`SecretWriter` persists it, and response DTOs expose only `secretSet` (D-012/D-023).

The exporter-facing JSONB contract uses the field names already documented on the entity
and in the architecture: SFTP `remote_path` / `host_key_fingerprint` and FTPS
`remote_path` / `implicit_tls` (S3 retains `pathStyleAccess`). Public submission JSON is
still camelCase; approval translates it. V4 normalizes rows created before that boundary
was explicit.

Deletion is hard-delete only for a destination with no attempt history. Once any
`export_attempt` exists, the API returns 409 and directs the operator to pause the
destination. V4 changes the FK from cascade to `ON DELETE NO ACTION`, so a concurrent
attempt or direct SQL cannot silently erase delivery evidence. Secret rotation replaces
the destination's reference; the encrypted store has no deletion convention, so the old
secret row remains orphaned rather than inventing lifecycle policy here.

This decision completes destination CRUD/editor scope only. Export dispatch, retries,
and live destination connection tests remain with Phase 5 and do not claim IBM i host
validation.

### D-026 — Interim Java 21 runtime update
**Proposed** · 2026-12-15

The 0.3.0 archive contains Spring Boot 3.4.1. Move to 3.5.16 to update
the managed framework, security and persistence dependencies while keeping
the Java 21 runtime and existing application APIs. This supersedes the
Boot pin and Testcontainers override recorded earlier. Boot now manages
Testcontainers 1.21.4 directly. Retain the versioned Docker API path.

[Spring identifies 3.5.16 as its final open-source 3.5 release](https://spring.io/blog/2026/06/25/spring-boot-3-5-16-available-now/).
This change reduces exposure while a supported platform migration is evaluated.
Current same-line Tomcat, JDBC, Jackson and Logback patch versions override
the frozen defaults. Re-evaluate these overrides at the next platform upgrade.
Check the runtime classpath, packaged libraries, unit tests, licensing and
PostgreSQL migrations on JDK 21 before accepting changes to these versions.
