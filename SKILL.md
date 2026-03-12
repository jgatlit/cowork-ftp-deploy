# deploy-to-ftp

> Transferrable skill for deploying Claude Cowork artifacts to client portals via FTP.
> General-purpose — works with any Claude Code project that produces HTML deliverables.
> Drop this file + `.env` into any workspace.

## Trigger

Invoke when HTML artifacts are ready for deploy.

```
/deploy-to-ftp --client {client-slug} --project {project-slug}
```

## Prerequisites

### `.env` file (workspace root)

```env
FTP_IP=151.106.96.76
FTP_USER=u493732362.coworkpublish
FTP_PASS=<password>
# Account root: public_html/io/ — lftp starts here
```

**FTP Account:** Dedicated `coworkpublish` sub-account scoped to `public_html/io/`.
Username format: `u493732362.coworkpublish` (Hostinger prepends the main account ID).

**Password contains special characters (`!#@$`).** Do NOT pass inline with lftp `-u` flag.
Use env var expansion instead:

```bash
source .env
export LFTP_PASSWORD="$FTP_PASS"
lftp -e "set ssl:verify-certificate no; open -u $FTP_USER,\$LFTP_PASSWORD ftp://$FTP_IP; ls; bye"
```

**Fallback:** The main account `u493732362.io.noboxai.com` can also write to `io/`
but starts at `public_html/` — all lftp commands must prefix paths with `io/`.

### Required tools

- `lftp` — FTP client (handles SSL, mkdir, put)
- `curl` — verification

### Skill assets (co-located with this file)

- `dashboard-template.html` — vanilla JS dashboard shell, deploy once per client

---

## URL Structure

All Cowork artifacts publish under the `/io/` path prefix:

```
https://io.noboxai.com/io/{client-slug}/                              <- client root
https://io.noboxai.com/io/{client-slug}/dashboard/index.html          <- client activity dashboard (vanilla JS)
https://io.noboxai.com/io/{client-slug}/projects.json                 <- manifest (drives dashboard)
https://io.noboxai.com/io/{client-slug}/{project-slug}/index.html     <- project artifact
https://io.noboxai.com/io/{client-slug}/{project-slug}/meta.json      <- project metadata
```

### Examples

```
https://io.noboxai.com/io/kaleido-life/dashboard/
https://io.noboxai.com/io/kaleido-life/projects.json
https://io.noboxai.com/io/kaleido-life/shenai-mvp/index.html
https://io.noboxai.com/io/kaleido-life/shenai-mvp/meta.json
```

### Path depth implications

Artifacts at `/io/{client}/{project}/index.html` use:
- `./submit.php` — co-located submit handler (recommended)
- `../dashboard/` — client dashboard from any project
- `../{other-project}/` — cross-links between projects within same client

<!-- PLACEHOLDER: Password Protection (deferred)
Client directories are designed to support HTTP Basic Auth at the {client-slug}/ level.
When ready to enable:
1. Add `htpasswd` to required tools (from `apache2-utils`)
2. Generate .htpasswd: htpasswd -nb {user} {pass} > /tmp/deploy-htpasswd
3. Generate .htaccess:
   AuthType Basic
   AuthName "Client Portal"
   AuthUserFile /home/u493732362/public_html/io/{client_slug}/.htpasswd
   Require valid-user
4. Deploy both files to {client_slug}/ root via lftp
5. Update verify phase to expect 401 without credentials
6. Add htpasswd_user/htpasswd_pass to init phase parameters
7. Dashboard XHR to ../projects.json works under same-origin auth — no change needed
-->

---

## Architecture: Vanilla JS Dashboard (No Build Step)

The dashboard is a **static HTML shell** with inline vanilla JS. It fetches `../projects.json` at page load and renders the project table client-side.

### Data flow

```
deploy project -> upload meta.json to /io/{client}/{project}/
               -> update projects.json at /io/{client}/
               dashboard/index.html reads projects.json on page load (XHR)
               -> renders sorted table from manifest
```

### Why this architecture

- **No rebuild on deploy.** Dashboard HTML is deployed once per client. Only `projects.json` changes.
- **No build tools.** Vanilla JS, zero dependencies, runs on any static host.
- **Inspectable.** `projects.json` is human-readable, curl-able, debuggable.
- **Offline-friendly.** Browser caches the shell; only the manifest fetch is live.

### File responsibilities

| File | Deployed | Changes when |
|------|----------|-------------|
| `dashboard/index.html` | Once per client | Dashboard template changes (rare) |
| `projects.json` | Every project deploy | Project added, metadata updated |
| `{project}/meta.json` | Per project deploy | That project's metadata changes |

---

## Execution Flow

```
INIT (Phase 0-1) -> PROJECT DEPLOY (Phase 2-3) -> FINALIZE (Phase 4-5)
     |                                                  |
     check/create dashboard                     update projects.json
     check/create projects.json                 verify all URLs
```

### Phase 0: Resolve Parameters

```
INPUTS:
  client_slug    — client identifier (e.g., "kaleido-life", "secondact", "hhe")
  client_name    — display name (e.g., "Kaleido Life") — resolved from client-registry or prompted
  project_slug   — project task identifier (e.g., "shenai-mvp", "tier-refactor")
  artifact_files — list of files in output/ to deploy
  project_meta   — { name, date, summary, version, status, decisions_count, diagrams_count, respondent }

DERIVED:
  base_url       = https://io.noboxai.com/io/{client_slug}
  project_url    = {base_url}/{project_slug}/
  dashboard_url  = {base_url}/dashboard/
  manifest_url   = {base_url}/projects.json
```

### Phase 1: Initialize Client Portal

**This phase runs FIRST, before any project work.** It ensures the client directory, dashboard, and manifest exist.

#### 1a: Check remote state

```bash
# Check if client directory exists and what's in it
source .env && export LFTP_PASSWORD="$FTP_PASS" && \
  lftp -e "set ssl:verify-certificate no; \
  open -u $FTP_USER,\$LFTP_PASSWORD ftp://$FTP_IP; \
  ls ${CLIENT_SLUG}/; bye" 2>&1
```

Parse output to determine state:
- **No such directory** → full init (create dir + dashboard + empty manifest)
- **Directory exists, no dashboard/** → deploy dashboard + check manifest
- **Directory exists, has dashboard/** → check manifest sync

#### 1b: Check dashboard status

```bash
curl -s -o /dev/null -w "%{http_code}" "${base_url}/dashboard/"
```

- **200** → dashboard exists, skip deploy
- **404** → deploy dashboard template

#### 1c: Deploy dashboard (if needed)

```bash
cp /path/to/dashboard-template.html /tmp/deploy-dash-index.html

source .env && export LFTP_PASSWORD="$FTP_PASS" && \
  lftp -e "set ssl:verify-certificate no; \
  open -u $FTP_USER,\$LFTP_PASSWORD ftp://$FTP_IP; \
  mkdir -p ${CLIENT_SLUG}; \
  cd ${CLIENT_SLUG}; \
  mkdir -p dashboard; \
  put /tmp/deploy-dash-index.html -o dashboard/index.html; \
  bye"
```

#### 1d: Check/create projects.json manifest

```bash
curl -s "${base_url}/projects.json"
```

- **Valid JSON returned** → parse and hold in memory for Phase 4
- **404 or invalid** → initialize empty manifest:

```bash
cat > /tmp/deploy-projects.json << EOF
{
  "client_name": "${CLIENT_NAME}",
  "client_slug": "${CLIENT_SLUG}",
  "updated": "$(date +%Y-%m-%d)",
  "projects": []
}
EOF

source .env && export LFTP_PASSWORD="$FTP_PASS" && \
  lftp -e "set ssl:verify-certificate no; \
  open -u $FTP_USER,\$LFTP_PASSWORD ftp://$FTP_IP; \
  cd ${CLIENT_SLUG}; \
  put /tmp/deploy-projects.json -o projects.json; \
  bye"
```

**Init summary output:**
```
Client portal: {client_slug}
  Dashboard:    {exists|created}
  Manifest:     {exists ({N} projects)|created (empty)}
  Ready for project deploy.
```

---

### Phase 2: Stage Project Files

Copy output files to `/tmp/` with simple names (lftp can't handle spaces in filenames).

```bash
# Stage artifacts
cp "output/${ARTIFACT_FILE}" /tmp/deploy-index.html
cp "output/submit.php" /tmp/deploy-submit.php

# Stage project metadata
cat > /tmp/deploy-meta.json << EOF
{
  "name": "${PROJECT_NAME}",
  "slug": "${PROJECT_SLUG}",
  "date": "${DATE}",
  "summary": "${SUMMARY}",
  "version": "${VERSION}",
  "status": "${STATUS}",
  "decisions_count": ${DECISIONS},
  "diagrams_count": ${DIAGRAMS},
  "respondent": "${RESPONDENT}",
  "artifacts": {
    "primary": "index.html",
    "submit": "submit.php"
  }
}
EOF
```

### Phase 3: Deploy Project

```bash
source .env && export LFTP_PASSWORD="$FTP_PASS" && \
  lftp -e "set ssl:verify-certificate no; \
  open -u $FTP_USER,\$LFTP_PASSWORD ftp://$FTP_IP; \
  cd ${CLIENT_SLUG}; \
  mkdir -p ${PROJECT_SLUG}; \
  cd ${PROJECT_SLUG}; \
  put /tmp/deploy-index.html -o index.html; \
  put /tmp/deploy-submit.php -o submit.php; \
  put /tmp/deploy-meta.json -o meta.json; \
  ls; bye"
```

**FTP gotchas (validated across 28+ deploys):**

| Issue | Fix |
|-------|-----|
| SSL cert mismatch on hostname | Use IP `151.106.96.76`, `set ssl:verify-certificate no` |
| Multi-line heredoc commands fail in lftp | Use semicolons on single line |
| Filenames with spaces break lftp | Stage to `/tmp/` with simple names first |
| `cd public_html` fails | lftp already starts in upload root — just `cd {slug}` |
| Main account vs coworkpublish account | `coworkpublish` starts in `public_html/io/` (no prefix needed). Main account starts in `public_html/` — must prefix all paths with `io/` |
| Password with special chars (`!#@$`) | Do NOT use `-u user,pass` — shell mangles it. Use `export LFTP_PASSWORD` + `open -u user,\$LFTP_PASSWORD` inside `-e` string |

---

### Phase 4: Update Manifest (projects.json)

After successful project deploy, update the client manifest so the dashboard reflects the new/updated project.

#### 4a: Fetch current manifest

```bash
curl -s "${base_url}/projects.json"
```

#### 4b: Update manifest

Read the existing `projects` array. Either:
- **Replace** entry with matching `slug` (update existing project)
- **Append** new entry (first deploy for this project)

Then set `updated` to today's date.

```bash
# Build updated manifest — the deploying Claude Code instance constructs this
# by parsing the fetched JSON + merging the new project_meta
cat > /tmp/deploy-projects.json << 'EOF'
{
  "client_name": "{CLIENT_NAME}",
  "client_slug": "{CLIENT_SLUG}",
  "updated": "{TODAY}",
  "projects": [
    // ... existing entries with this project's entry replaced/appended
  ]
}
EOF
```

#### 4c: Upload updated manifest

```bash
source .env && export LFTP_PASSWORD="$FTP_PASS" && \
  lftp -e "set ssl:verify-certificate no; \
  open -u $FTP_USER,\$LFTP_PASSWORD ftp://$FTP_IP; \
  cd ${CLIENT_SLUG}; \
  put /tmp/deploy-projects.json -o projects.json; \
  bye"
```

**The dashboard auto-refreshes on next page load** — no dashboard redeploy needed.

---

### Phase 5: Verify

```bash
# Project artifact
curl -s -o /dev/null -w "%{http_code}" "${base_url}/${PROJECT_SLUG}/"

# Project meta.json
curl -s -o /dev/null -w "%{http_code}" "${base_url}/${PROJECT_SLUG}/meta.json"

# Dashboard
curl -s -o /dev/null -w "%{http_code}" "${base_url}/dashboard/"

# Manifest (and validate it contains new project)
curl -s "${base_url}/projects.json" | grep -q "${PROJECT_SLUG}"
```

**Expected:** all return 200, manifest grep succeeds.

<!-- PLACEHOLDER: When password protection is enabled, add:
curl -s -o /dev/null -w "%{http_code}" -u "user:pass" ...  -> expect 200
curl -s -o /dev/null -w "%{http_code}" ...                  -> expect 401
-->

### Phase 6: Notify (optional)

```bash
curl -X POST https://io.noboxai.com/notify.php \
  -H "Content-Type: application/json" \
  -d '{
    "project": "'"${PROJECT_NAME}"'",
    "slug": "'"${CLIENT_SLUG}/${PROJECT_SLUG}"'",
    "date": "'"${DATE}"'",
    "qa_score": '"${QA_SCORE}"',
    "respondent": "'"${RESPONDENT}"'",
    "decisions_count": '"${DECISIONS}"',
    "diagrams_count": '"${DIAGRAMS}"',
    "urls": {
      "briefing": "'"${base_url}/${PROJECT_SLUG}/"'",
      "input_form": "'"${base_url}/${PROJECT_SLUG}/input-form/"'",
      "submit": "'"${base_url}/${PROJECT_SLUG}/submit.php"'"
    }
  }'
```

---

## projects.json Schema

The manifest is the single source of truth for the dashboard. Structure:

```json
{
  "client_name": "Kaleido Life",
  "client_slug": "kaleido-life",
  "updated": "2026-03-11",
  "projects": [
    {
      "name": "shenAI MVP Visual Redesign",
      "slug": "shenai-mvp",
      "date": "2026-03-09",
      "summary": "8/8 decisions confirmed. Implementation scope locked.",
      "version": "v2",
      "status": "flywheel-complete",
      "decisions_count": 8,
      "diagrams_count": 4,
      "respondent": "Craig Du Bruyn",
      "artifacts": {
        "primary": "index.html",
        "submit": "submit.php"
      }
    },
    {
      "name": "Client Update March 2026",
      "slug": "client-update-2026mar09",
      "date": "2026-03-09",
      "summary": "92% MVP complete, 9/10 items shipped in 24hrs.",
      "version": "v1",
      "status": "live",
      "decisions_count": 0,
      "diagrams_count": 3,
      "respondent": "Craig Du Bruyn",
      "artifacts": {
        "primary": "index.html"
      }
    }
  ]
}
```

### Status values (recognized by dashboard JS)

| Value | Meaning |
|-------|---------|
| `live` | Published and active |
| `pending` | Awaiting client response (shows decision count) |
| `flywheel-active` | Client responded, iteration in progress |
| `flywheel-complete` | All decisions resolved, implementation locked |
| `internal` | Internal/operator-facing, not client-visible |
| `superseded` | Replaced by newer version |

---

## Dashboard Behavior

The dashboard shell (`dashboard-template.html`) is vanilla JS with zero dependencies:

- **Loads** `../projects.json` via XHR on page load
- **Sorts** projects by `date` descending (most recent first)
- **Renders** table rows using the same CSS/badge system as the global CSA dashboard
- **Shows** loading state while fetching, error state on failure
- **Sets** page title and header from `client_name`
- **Links** to projects using relative paths: `../{slug}/`

### Dashboard does NOT need redeployment when:
- A new project is deployed (just update `projects.json`)
- A project's metadata changes (just update `projects.json`)
- A project is removed (just remove from `projects.json`)

### Dashboard DOES need redeployment when:
- The template CSS/JS/layout changes
- New badge types are added
- The artifact link structure changes

---

## Client Registry

Track clients locally:

```
.client-registry.json  (workspace root)
```

```json
{
  "clients": {
    "kaleido-life": {
      "name": "Kaleido Life",
      "created": "2026-03-09",
      "projects": ["shenai-mvp", "client-update-2026mar09"]
    },
    "secondact": {
      "name": "SecondAct Society",
      "created": "2026-03-04",
      "projects": ["digital-jay", "ingestion-pipeline", "lead-capture", "knowledge-sources-v2"]
    }
  }
}
```

Updated on every deploy. Used to resolve `client_slug` -> `client_name` without hitting the server.

---

## Migration from Flat Structure

Current CSA deployments use flat `/{project-slug}/` URLs at the `public_html` root.
New Cowork deployments use `/io/{client-slug}/{project-slug}/` via the scoped FTP account.

1. New structure deploys under `/io/` — completely separate namespace, no collision
2. Old URLs remain live at `/{project-slug}/` — do NOT delete
3. Old and new coexist indefinitely — do NOT redirect (clients may have shared direct links)

---

## Transferring This Skill

To use in any Claude Code workspace:

1. Copy `SKILL.md` + `dashboard-template.html` to target project (or `~/.claude/skills/deploy-to-ftp/`)
2. Create `.env` with FTP credentials in workspace root
3. Ensure `lftp` is available (`apt install lftp` or equivalent)

### Minimum `.env`

```env
FTP_IP=151.106.96.76
FTP_USER=u493732362.coworkpublish
FTP_PASS=<password>
# Account root: public_html/io/ — lftp starts here
```

### CLAUDE.md snippet for target projects

```markdown
## Deployment

Artifacts deploy to `io.noboxai.com/io/{client-slug}/{project-slug}/index.html` via FTP.
Client dashboards at `/io/{client-slug}/dashboard/` auto-update from `projects.json`.
See `deploy-to-ftp` skill for full protocol.

- **FTP**: Use IP `151.106.96.76`, `set ssl:verify-certificate no`
- **Upload root**: `public_html/io/` (coworkpublish account starts here)
- **Credentials**: `.env` in workspace root
- **Skill**: `~/.claude/skills/deploy-to-ftp/SKILL.md`
- **Dashboard template**: `~/.claude/skills/deploy-to-ftp/dashboard-template.html`
```
