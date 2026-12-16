<!-- ============ CURRENT STATE (rewrite at end of each session) ============ -->

## Current State

**Last updated:** 12-13-2026  
**Active workstream:**  
**Status:**

- **Website repository:**
- **Host repository path:**
- **Active container:**
- **Preserved container:**
- **Frontend startup:**
- **Frontend host mapping and check:**
- **Local hostname observation:**

### Run the local environment

Run these commands from the website repository directory. Keep the backend bound to the host loopback address.

**Normal startup when the container already exists:**

```bash
cd "/run/media/chris/Storage/git/Taiborne Group, LLC/Lumetis, LLC/Lumetis/lumetis-main"

# Check whether the container is already running.
podman ps -a --filter name=lumetis-dev

# Run this only if lumetis-dev is stopped; it starts Vite and runs predev.
podman start lumetis-dev

# Start Decap only if it is not already listening (8081 = hex 1F91).
podman exec lumetis-dev sh -c \
  'cat /proc/net/tcp /proc/net/tcp6 | grep -qi ":1F91 .* 0A"'
# If that check finds no listener, run:
podman exec -d lumetis-dev \
  node node_modules/@decap/cli/dist/cli.cjs dev --host 0.0.0.0
```

Do not run `podman start` against a container that is already running, and do not launch a second Decap process when the 8081 listener is already present.

**If the container does not exist and needs to be recreated** (the backup container is separate; do not overwrite it):

```bash
cd "/run/media/chris/Storage/git/Taiborne Group, LLC/Lumetis, LLC/Lumetis/lumetis-main"

podman run -d \
  --name lumetis-dev \
  --network pasta \
  -p 0.0.0.0:5173:8080 \
  -p 127.0.0.1:8081:8081 \
  -v "$PWD:/workspace:rw,Z" \
  -w /workspace \
  docker.io/oven/bun:latest \
  bun run dev -- --host 0.0.0.0

podman exec -d lumetis-dev \
  node node_modules/@decap/cli/dist/cli.cjs dev --host 0.0.0.0
```

**Verify both services:**

```bash
podman ps --filter name=lumetis-dev

# Frontend should return HTTP 200.
curl -I --max-time 5 http://127.0.0.1:5173/

# Proxy root is not a defined API route; an Express 404 is expected.
curl -i --max-time 5 http://127.0.0.1:8081/

# Confirm the proxy listener inside the container (1F91 is hexadecimal port 8081).
podman exec lumetis-dev sh -c \
  'cat /proc/net/tcp /proc/net/tcp6 | grep -i ":1F91" || true'
```

Then open:

- Website: `http://127.0.0.1:5173/`
- Decap admin: `http://127.0.0.1:5173/admin/`

The Decap CLI launched with `podman exec -d` is a separate process; starting/restarting the container starts Vite but does not automatically start that detached proxy process. Run the `podman exec -d` command after each container start. No persistent combined startup script or package change has been made.

### Decisions locked in

- Work on `ItsCDubb/lumetis-main` using `development`; leave `main` untouched.
- Preserve the existing website design and working infrastructure; inspect before changing or rebuilding anything.
- Position Lumetis around understanding business operations, identifying systems/process/technology friction, and improving outcomes. AI and implementation technologies are capabilities, not the whole offer.
- Prefer FOSS, existing tools, and free options. Spend only when a paid service solves a justified problem.
- Do not depend on Systenica for the immediate publishing workflow; it is not ready for operational use.
- Keep the unauthenticated Decap proxy host-published on loopback only.
- Keep local backend connectivity and Netlify OAuth as separate investigations.
- Do not change CMS, OAuth, Vite, package, or repository configuration until the observed behavior demonstrates a need.

### Decision NOT taken (so future sessions don't relitigate)

- Whether the proposed **$300 Independent Operational & Technology Assessment** price should be displayed publicly. Its deliverables include assessment of existing systems/processes, operational bottlenecks and underlying causes, 2–3 implementation strategies, realistic time/cost estimates, and a written report the client owns. The engagement is limited to two consulting hours; implementation remains optional.
- The final CMS and scheduling implementation. Decap is being tested as an editorial interface; it does not provide native timed publishing. Netlify-hosted publishing with separate scheduling automation remains a proposal, not a finalized architecture.
- Final website copy, page structure, and Ideal Client Profile criteria.
- The root cause and final fix for the Decap/Netlify OAuth failure.
- Whether to create a persistent one-command startup arrangement for Vite and Decap. Current verified approach is two commands; do not change project scripts without authorization.

### Open questions / blockers

- [ ] Verify that the CMS can load collection entries through the local backend. The observed OPTIONS 204 and POST 200 establish successful browser-to-proxy API communication, but do not prove collection data was returned and rendered.
- [ ] Do not save or publish CMS content until the target behavior and repository write path are understood.
- [ ] Separately investigate the Netlify `/auth/done` failure from the first failing request/redirect in the browser Network panel. Previously completed popup-opener and response-header checks should not be repeated without a specific reason.
- [ ] Once authentication works, verify the complete Decap-to-GitHub publishing flow on `development`.
- [ ] Inspect the current `development` branch and live site to establish the actual application structure, routes, content model, and deployment workflow.
- [ ] Finalize the diagnostic offer and decide whether its price is public.
- [ ] Determine whether Decap is compatible with the existing site and choose the simplest reliable scheduler, if needed.

### Next steps

1. Next session, verify whether Decap actually loads collection entries through the local backend. Do not repeat the already successful OPTIONS/POST connectivity check without a specific reason.
2. Diagnose Netlify OAuth independently, then test publishing to the `development` branch and verify the site build/deploy path.
3. After the publishing pipeline is understood, return to the actual business objective: finalize the site content/positioning and the entry-level diagnostic offer, rather than spending more time polishing development infrastructure.

### Session boundary

This update records the work completed on **2026-12-13**. The full historical conversation context remains below this section, unchanged. The root cause of the container startup failure was SELinux label mismatch; the private `:Z` bind mount fixed it. The Vite frontend is confirmed running with HTTP 200, the Decap proxy is confirmed listening and reachable from the host, and the admin interface opens. The browser's OPTIONS preflight returned 204 and its POST to `/api/v1` returned 200 OK, confirming browser-to-proxy API communication. Collection-data loading, Netlify OAuth, and end-to-end publishing remain unverified. The Git working tree is clean, and local `development` matches `origin/development`.

### Pointers

- **Full historical discussion:** `Conversation Context` below; preserved without modification.
- **Website repository:** `ItsCDubb/lumetis-main` — work on `development`, leave `main` untouched.
- **Context repository:** `ItsCDubb/lumetis-context`, branch `main`.
- **Publishing requirements:** Write when available (typically Sunday), schedule for the 1st or 15th, publish automatically, avoid a recurring CMS subscription, and retain ownership of Markdown content.

<!-- ================= END CURRENT STATE ================= -->
