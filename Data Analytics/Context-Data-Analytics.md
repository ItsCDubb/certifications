<!-- ============ CURRENT STATE (rewrite at end of each session) ============ -->

## Current State

**Last updated:** 12-16-2026
**Active workstream:** Alex The Analyst — Data Analyst Bootcamp (MySQL)
**Current lesson:** MySQL JOINs
**Status:** Classroom environment started; ready to continue the JOINs lesson.

### Data Analytics coursework

- Following the **Alex The Analyst Data Analyst Bootcamp**.
- Currently working through MySQL, having covered basic SELECT queries, WHERE conditions, comparison operators, LIKE, GROUP BY, aggregate functions, ORDER BY, LIMIT, and the distinction between WHERE and HAVING.
- The current lesson/workstream is **MySQL JOINs**.
- Learning approach: understand what each clause does and why, rather than memorizing query patterns. Explain misunderstandings directly and with simple examples when useful.
- The classroom database is `Parks_and_Recreation`; the employee tables used in earlier exercises include `employee_demographics` and `employee_salary`.
- Continue from the JOINs lesson. Do not restart earlier lessons unless requested.

### Classroom MySQL environment

**Container:** `alex-mysql`  
**Runtime:** Podman (rootless)  
**Database:** `Parks_and_Recreation`  
**Host port mapping:** `127.0.0.1:3306:3306`

#### Start the environment after shutting down the computer

Run these commands in the terminal, in order:

```bash
# Start the user Podman socket.
systemctl --user start podman.socket

# Start the existing MySQL classroom container.
podman start alex-mysql

# Confirm the container is running.
podman ps
```

The `alex-mysql` container should appear in the output of `podman ps`.

#### Connect to MySQL

```bash
podman exec -it alex-mysql mysql -uroot -p
```

Enter the MySQL root password when prompted. The `-p` option prompts securely; do not omit it.

#### Select and verify the classroom database

Run these commands after connecting to the MySQL prompt:

```sql
SHOW DATABASES;
USE Parks_and_Recreation;
SHOW TABLES;
```

To leave the MySQL prompt:

```sql
exit;
```

#### Useful recovery checks

If `podman start alex-mysql` reports that the container is already running, do not try to start a second container. Check it with:

```bash
podman ps -a --filter name=alex-mysql
```

If the container is stopped, start the existing container with `podman start alex-mysql`. Do not recreate it or remove its volume as a routine startup step; the existing container and its database storage should be preserved.

### Other project context

- **Website repository:** `ItsCDubb/lumetis-main`
- **Host repository path:** `/run/media/chris/Storage/git/Taiborne Group, LLC/Lumetis, LLC/Lumetis/lumetis-main`
- **Active container:** `lumetis-dev`
- **Preserved container:** backup container (do not overwrite)
- **Frontend startup:** `podman start lumetis-dev` only when it is stopped; Vite runs `predev`.
- **Frontend host mapping and check:** `0.0.0.0:5173:8080`; verify with `curl -I --max-time 5 http://127.0.0.1:5173/`.
- **Decap proxy:** host-published on loopback at port 8081; start its detached process after each container start only if it is not already listening.
- **Local hostname observation:** not recorded.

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

1. Continue the Alex The Analyst bootcamp with the MySQL JOINs lesson.
2. Use the classroom startup and connection commands above after each full computer shutdown.
3. Update the Data Analytics coursework notes as new SQL concepts are covered; preserve useful explanations and corrections to earlier misunderstandings.
4. In a separate workstream, resume the website publishing investigation from the open questions above when appropriate.

### Session boundary

This update records the Data Analytics coursework state as of **2026-12-16**. The MySQL classroom container `alex-mysql` has been started for the current session. The startup commands above are the commands provided for subsequent sessions. The current lesson is MySQL JOINs; the conversation context/history can be appended or refreshed separately without replacing this current-state record.

### Pointers

- **Full historical discussion:** `Conversation Context` below; preserve it when updating this current-state section.
- **Website repository:** `ItsCDubb/lumetis-main` — work on `development`, leave `main` untouched.
- **Context repository:** `ItsCDubb/lumetis-context`, branch `main`.
- **Publishing requirements:** Write when available (typically Sunday), schedule for the 1st or 15th, publish automatically, avoid a recurring CMS subscription, and retain ownership of Markdown content.

<!-- ================= END CURRENT STATE ================= -->
