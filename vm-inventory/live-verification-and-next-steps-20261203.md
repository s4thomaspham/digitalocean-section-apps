# Live VM verification and recommended next steps

Audit date: 3 December 2026. Checks were performed over SSH through the available Section VPN connection. This report reconciles the five existing VM inventories with the KY handover and the application mapping draft.

## Executive conclusion

The inventory is a useful baseline, but the handover and the earlier application mapping need several corrections before a migration or retirement plan is finalised:

1. **GlitchTip is configured and running on 128.199.104.112**, behind `sentry.wearesection.com`, rather than on the .213 host listed in the handover.
2. **Order has a local Laravel/PHP backend on 157.230.248.41**, a managed MySQL dependency, and a WebSocket route to `order-soketi`. It is more than a leftover domain configuration.
3. **Authentik is running on .41 and uses the PostgreSQL 16 service.** The Authentik configuration on .213 points to a local port with no observed listener and returned HTTP 502 during the local check. Treat the .213 configuration as a cleanup candidate, subject to dependency confirmation.
4. **Dokku domain mappings resolve several earlier guesses.** `cfssff.com`, the two prototype domains, and the Section website aliases can now be linked to specific Dokku applications.
5. **A new application, `section-island`, and the `wearesection.my.conf` vhost are missing from the saved .41 inventory.** The other saved container names and enabled vhost filenames match the live lists collected in this audit.
6. **Mongo admin needs investigation.** Two local HEAD checks returned HTTP 502. Docker reported a lifetime restart count of **37,283** for `mongo-express`, with very recent startup timestamps. This is evidence of repeated historical restarts and recent restart activity; the cause has not been established.
7. **SSH cannot establish the original human owner or whether an app is still needed.** Keep original maintainers from the handover separate from incoming owners. KY and business contacts must still confirm ownership, usage and keep/retire decisions.

## Scope and evidence

Read-only checks covered Docker container status and selected inspect metadata, running systemd services, selected installed package versions, listening ports, Nginx configuration/routing, document-root existence, operating-system identity, disk/memory snapshots, selected DNS answers and DigitalOcean public/Reserved IP metadata. On .41, additional checks read Dokku domain reports, generated routing directives and a small allowlist of non-secret database settings. No credentials or application database contents were exported.

No service was restarted, container recreated, configuration changed, migration executed or data deleted. Local HTTPS HEAD requests were sent to selected root paths, without credentials or following redirects. They bypassed public DNS using `--resolve` and disabled certificate validation to inspect the local route. Their results do not validate public TLS, authenticated workflows or actual business usage. Nginx configuration tests passed on all five hosts; warnings were present on some hosts.

Evidence is stored in [live-audit-20261203](live-audit-20261203/). JSON filenames use the management IP; `-followup` files contain additional routing/dependency checks, and `-checks` files contain network metadata and local HTTP results. These observations refine [handover-reconciliation.md](handover-reconciliation.md); the saved inventory files have not been silently replaced by this report.

## Server verification

| Management IP | Hostname | Observed OS | Docker containers | Enabled vhost files | Important observations |
| --- | --- | --- | --- | --- | --- |
| 128.199.104.112 | astaroar | Debian GNU/Linux 10 (buster) | 8 total, 7 running | 4 | GlitchTip and AStar-related PHP sites coexist. Root filesystem: 34G used / 60G (60%). |
| 157.230.248.41 | internal-tools-v1 | Ubuntu 22.04.5 LTS | 49 total, 49 running | 45 | Shared app/Dokku host. Root: 123G / 155G (80%); separate data mount: 19G / 100G (20%). |
| 188.166.188.213 | ocbc-only | Ubuntu 16.04.7 LTS | 9 total, 9 running | 32 | OCBC staging, Gitea, Meli and monitoring. Root: 128G / 156G (82%); /mnt/ext1: 143G / 197G (76%). |
| 206.189.85.45 | vpn-ubuntu2204-1vcpu-1gb-sgp1-01 | Ubuntu 22.04.5 LTS | 6 total, 6 running | 2 | Firezone stack uses firezone/firezone:0.7.36. Root: 18G / 25G (73%). |
| 68.183.235.45 | runners | Ubuntu 22.04.5 LTS | 18 total, 18 running | 6 | Runners, n8n, Simstudio, Mongo admin and Kener. Initial Docker listing timed out; a longer retry returned 18 running containers. |

The `glitchtip-migrate-1` container on .112 is exited with code 0; its name/status are consistent with a completed one-off migration job, not proof of an application outage. Confirm its intended lifecycle with KY. Disk figures are filesystem snapshots, not a measured migration payload. The .213 root filesystem and `/mnt/ext1` must both be considered when sizing backups and the destination; the earlier 123/155G assumption is insufficient. Read-only snap loop mounts reporting 100% are not included in the capacity concern.

### Inventory drift and version checks

The saved lists contain 236 records. Comparing the collected names shows all 89 saved container names are still present; .41 adds one container, for 90 live container records in total. All 88 saved enabled vhost filenames are present; .41 adds one vhost, for 89 enabled vhost files. All 59 saved host-service names appear in the collected running-service lists. These checks validate presence and runtime state, not business ownership or functional correctness.

The installed-package query corroborated explicit package versions in the saved inventory wherever the named package was returned by the query, including Nginx on all five hosts and CloudPanel on the three CloudPanel hosts. Some PHP/service rows still say `Not collected`; do not interpret them as absent. Package-query evidence is in the `-packages.json` files.

Some saved Docker image cells show short image IDs. `docker inspect` provides the following configured references on .41:

| Inventory record | Saved image cell | Configured image reference observed |
| --- | --- | --- |
| C-027 dockhand-postgres-1 | 87e04d274d18 | postgres:16-alpine |
| C-031 portainer_agent | 7694bd834ce7 | portainer/agent:2.33.7 |
| C-034 seatsurfing-admin-ui-1 | 4b70b5b2af35 | seatsurfing/admin-ui |
| C-035 seatsurfing-booking-ui-1 | 4105231eaa91 | seatsurfing/booking-ui |

Other differences between displayed image names and inspect references include registry prefixes. A configured tag or `latest` is not a verified immutable version; record the image digest during implementation planning if reproducibility is required. Do not infer an upgrade solely because a short image ID was resolved to a named reference.

### Management IP versus Reserved IP

DigitalOcean metadata explains why some DNS answers differ from the management IP. Do not classify these differences alone as wrong-server mappings.

| Host management IP | Reserved IP observed in metadata | Matching DNS answers observed from the server |
| --- | --- | --- |
| 128.199.104.112 | 104.248.97.241 | sentry.wearesection.com |
| 157.230.248.41 | 163.47.8.146 | order.wearesection.com, auth.wearesection.com, auth.ripplewerkz.co |
| 188.166.188.213 | 167.172.4.153 | Reserved IP confirmed in metadata; OCBC whitelist choice still requires Cat Vu/client confirmation |
| 206.189.85.45 | 146.190.5.36 | vpn.wearesection.com |
| 68.183.235.45 | No value returned by the metadata field | agents, agents-2, mongodb.cms2 and uptime.cms resolve to 68.183.235.45 |

## Verified application mapping and corrections

| Application / group | Live technical evidence | Conclusion and remaining question |
| --- | --- | --- |
| GlitchTip | .112: web/worker, PostgreSQL 17 and Valkey containers; `sentry.wearesection.com` proxies to local port 8000, published by the web container; local HEAD 200. | Hosting and route confirmed. Ask KY whether this replaced the .213 instance and which projects send events. Correct the handover location before choosing a target. |
| Order | .41: `/home/wearesection-order/htdocs/order.wearesection.com/public`; route through local Nginx 8080 to PHP-FPM 18005; Laravel `artisan` exists. WebSocket route to port 6001, published by `order-soketi`; local HEAD 302. | Local app/backend and realtime dependency confirmed. Allowlisted settings specify MySQL `orders` on a DigitalOcean managed database endpoint, port 25060. Plan app files, managed-DB access and realtime together; do not assume its DB is inside this VM. No DB connection/query was tested. |
| Authentik on .41 | Auth domains proxy to 7080/7443, published by `authentik-server-1`; both checked domains return 302. Server and worker settings target `postgresql_16`, which is a network alias of `authentik-postgresql_16-1`. | Active configured DB target is PostgreSQL 16. The PostgreSQL 12 container is also running but has network mode `none`; it is not the configured target of these app containers. Retain it until KY confirms rollback/data-retention requirements and any other consumers. |
| Authentik on .213 | Auth vhost upstream is `127.0.0.1:7443`; no 7443 listener observed; no Authentik container in the collected list; local auth HEAD returns 502. | The local route is not working at audit time. DNS for the checked auth domains points to .41's Reserved IP. Ask KY about remaining callers before removing the .213 vhost/certificate/config. |
| OCBC SFF 2026 | Dokku domain report and generated app Nginx config explicitly map `cfssff.com` to `ocbc-sff-digital-2026`; matching app container runs; local HEAD 200. | Domain-to-app mapping confirmed. The similarly named MongoDB container remains a likely dependency; validate the app DB connection/backup arrangement before migration. Original human owner remains unconfirmed. |
| OCBC MOA prototype | Dokku maps `prototype-one.dokku.wearesection.com` to `ocbc-moa-prototype`, with a generated upstream to the running container IP. | Earlier alias uncertainty resolved. Ask KY/project users whether it is still required; a running prototype is not automatically disposable. |
| OCBC SFF prototype | Dokku maps `prototype-two.dokku.wearesection.com` to `ocbc-sff-digital-prototype`, with a generated upstream to the running container IP. | Earlier alias uncertainty resolved; confirm owner, usage and data-retention requirements. |
| Section website production | Dokku maps `wearesection.com` and `section-website-prod.dokku.wearesection.com` to the running `section-website-prod` app. | Configured mapping differs from the handover's WPVIP description. Confirm current public DNS and the canonical production deployment with KY/Shawn/Anthony before classifying this container as legacy. This audit did not test the public main website. |
| Section website staging | Dokku maps `beta-v1.wearesection.com` to `section-website-staging`. | Staging alias confirmed; keep separate from the public production-hosting question. |
| Section Island | New running `section-island.web.1`; Dokku aliases include `section-island.dokku.wearesection.com`, `wearesection.my`, `www.wearesection.my`; new outer vhost `wearesection.my.conf`. | Add this application and its domains to the inventory. Ask KY for the original maintainer, business contact, repo and dependencies. |
| Other Dokku apps | Dokku domain report confirms named domains for Countdown, PDF downloader, eDM Generator, Keppel Plot6, CSL/ECO APIs, PRU FA, RAISE, Dashboard, Hello, Namecard, Wealth Day and UTCORS. Generated upstreams were collected. | Technical app/domain grouping is stronger than name matching alone. Confirm per-app original owners and business usage; Dokku platform ownership does not establish hosted-app ownership. |
| Dokku configured-only entry | `sccb-nextjs` is present in the Dokku domain report, but no matching container appears in the .41 Docker list and no generated nginx.conf appeared in the collected routing output. | Add a configured/inactive-or-incomplete entry for review. Do not report it as a running app or merge it with the separate `sccb.ext2` vhost without confirmation. |
| Agents / n8n | .45: n8n app/worker/PostgreSQL/Redis containers are running in the retry list; vhost targets local 5678. Local root HEAD returns 401. | Runtime and route are consistent with n8n. The 401 may be an access-control layer; backend functionality and workflow usage were not tested. |
| Agent-2 / Simstudio | .45: agents-2 vhost targets local 8080 and realtime port 3002; Simstudio containers publish those ports in the Docker listing. Local root HEAD returns 401. | Port-level association supports Agent-2 → Simstudio. Ask KY/Cat Vu to confirm the intended application name and retirement conditions in RP row 4. |
| Mongo admin | .45: Mongo domain proxies to 8081 and has another configured route to 27017; `mongo-express` publishes 8081 in the retry list. Two local root HEAD samples returned 502. | Admin UI mapping is supported. The restart count was 37,283 at the later state check, with recent start times across samples. Ask KY to investigate restart policy, sanitized error logs, DB connectivity and configuration before choosing keep/retire. Do not assume the cause or treat this as a confirmed data-loss incident. |
| Uptime / Kener | .45: uptime.cms vhost targets local 3000, published by the running Kener container; Kener Redis is running. Root HEAD returns 401. | Port-level grouping supports Uptime → Kener. Ask Cat Vu/KY which checks and alert recipients are active before applying RP row 6. |
| Inventory / Snipe-IT | .41: inventory domain serves a local PHP document root through PHP-FPM 18004; root HEAD 302. | A local PHP application route exists; absence of a Snipe-IT Docker container is not evidence of absence. Confirm DB/uploads and Aliff's retention decision. |
| GetOutline | .41: SG/MY Outline containers plus PostgreSQL/Redis are running. `my.wiki.wearesection.com` proxies to 5000; `wiki.gravitas.my` to 5001; container port metadata supports the two routes. SG root HEAD 200. | Both instances exist, including SG described as NEW in the plan. Confirm shared DB/storage and user requirements before any cleanup. |
| Hotdesk | .41: SG/MY vhosts proxy to 7070; Seatsurfing server/DB/admin/booking containers are running. SG root HEAD returned 404. | Check the expected UI path and routing with Aliff/KY. A single root-path 404 does not establish that booking is broken or unused. |
| Resource | .41: resource domain has a local PHP route through 18001 and realtime proxy to 6002, published by `resource-soketi`. | Treat as a PHP app plus realtime dependency, not just a standalone Soketi service. Obtain original owner, business use and database details. |
| AStar / astaroar | .112: astaroar and astaroardev roots exist and proxy PHP to local 9740/9800. Root HEAD results are 200 and 403 respectively. | Technical PHP sites exist. KY/Lionel must still confirm project identity, owner, data dependencies and intended access policy. `eatme` remains a separate unresolved site. |
| Gitea | .213: Gitea and MySQL containers run; local root HEAD on its domain returned 403. | Keep app/DB grouping from the handover; verify expected access controls and authenticated Git/HTTP/SSH workflows with KY. Root 403 alone is not a reason to retire or migrate immediately. |
| PR Preview / Meli | .213: Meli and MongoDB containers run; preview domain returns local HEAD 200. | Runtime corroborates the handover grouping. Confirm active projects, non-OCBC consumers, persistent volumes, tokens and deploy workflows. |
| Filesystem, Tracker, Promotion | .213: document roots exist and configured PHP upstreams are present. Filesystem root returns 302; Tracker and SG Promotion return 200. | They respond locally; this does not answer whether teams still use them. Confirm with CMS/implementation, Tracy and OCBC SG/MY respectively. SG Promotion and `placeholder` share the cardpromos document root in Nginx; confirm alias/data coupling before retiring either. |
| OCBC staging | .213: staging vhosts/roots exist; OCBC root returns 401 locally. | Retain protected staging access while Cat Vu/CMS confirm folders, upload users, integration endpoints and whitelist IP. Do not infer inactivity from 401. |
| Section VPN | 206.189.85.45: Firezone 0.7.36, Caddy and PostgreSQL 15 containers run; vpn domain returns local HEAD 200. | Correct the To-do C1 wording that mentions 0.8. Maintenance planning must use the observed 0.7.36 baseline. No VPN configuration changes were made. |

## Recommended work sequence

The priorities below are proposed follow-up work, not executed changes. KY is the original-maintainer contact where recorded in `Internal Apps`; business contacts below are confirmation/routing contacts, not automatically original owners.

| Priority | Work item | Confirmation contact | Required output / completion condition |
| --- | --- | --- | --- |
| P1 | Correct locations and dependencies for GlitchTip, Order and Authentik. | KY; Nid for Order usage | Accepted app → domain → backend → database/storage map. Record management and Reserved IP separately. |
| P1 | Refresh the .41 inventory with Section Island, its vhost/domains, and the configured-only sccb-nextjs entry. | KY | Named original maintainer and business contact, repo, environment and keep/retire question for each new entry. Keep the original record IDs stable. |
| P1 | Resolve business usage on .213 before deciding its replacement scope. | Tracy/team for Tracker; OCBC SG/MY for Promotion; CMS/implementation for Filesystem; Cat Vu/KY for staging and Preview | Written keep/retire/archive response per app, including active users and retention obligations. Do not retire apps based on HTTP status or container age. |
| P1 | Clarify the website deployment and prototype identities. | KY; Shawn/Anthony for website routing/ownership confirmation | Confirm current public website hosting versus the WPVIP handover entry; record verified prototype aliases and confirm the owners of the hosted apps. |
| P1 | Recheck observed endpoint anomalies under expected access paths. | KY / relevant app contact; Aliff for Hotdesk | Explain .213 Authentik 502, repeated Mongo admin 502 and high restart count, Hotdesk root 404 and Gitea root 403. Separate retired configs, access restrictions and actual application errors. |
| P2 | Resolve target-server contradictions in the handover. | Planning team with KY; Nid as Order business contact | One accepted destination for GlitchTip/Order (RP 16 versus To-do D1) and Dokku (RP 30 points to .213, which is itself to be replaced). |
| P2 | Inventory persistent data and external services, then test restore. | KY plus the receiving implementation team | Per-app DB instance, volume/uploads, cron/jobs, secrets-transfer procedure, SSL renewal, SSO and network allow-lists; documented restore test. Include Order's managed MySQL dependency and both .213 filesystems. |
| P2 | Size the destination from measured data and workload. | Receiving infrastructure team | Separate live application data, backup space, container layers/logs and growth. Check performance history before choosing capacity; existing swap use alone is not proof of current memory pressure. |
| P2 | Review apparent legacy dependencies/configurations. | KY; app owners | Explain PostgreSQL 12 beside Authentik PostgreSQL 16, .213 Authentik route, prototype/demo apps and configured-only Dokku entries. Remove only after consumer and retention checks. |
| P2 | Confirm VPN inventory and operating baseline. | KY; Aliff; receiving infrastructure team | Record Firezone 0.7.36, VPN Reserved IP, backup/access procedure and observed performance complaints separately. |
| P3 | Prepare a staged migration/retirement runbook. | Planning/implementation team after confirmations | Per-app backup, validation, dependency order, maintenance window, DNS/whitelist change, rollback trigger, observation period and final retirement confirmation. |

Keep the shared infrastructure and applications intact while discovery answers are pending. The immediate deliverable is an accepted application/dependency map plus a decision log. A broad migration or cleanup is premature until target and usage questions are answered.

## Questions to take to KY

1. Does the current GlitchTip instance on .112 replace the .213 entry? Which projects send events, and who owns the retention/backup decision?
2. Can you confirm Order's current .41 deployment, managed MySQL dependency and Soketi integration? Who maintains Resource, which has a similar PHP/realtime layout?
3. Is the .213 Authentik vhost obsolete? Is the PostgreSQL 12 container on .41 intentionally retained for rollback or another consumer?
4. Who originally maintained Section Island and the Dokku-hosted project apps? What is sccb-nextjs's intended lifecycle? Please confirm repo and environment for each.
5. Does the public Section website still use WPVIP, or do the configured Dokku main-domain aliases serve a current role? Which aliases should remain?
6. Which Tracker, Promotion, Filesystem and Preview workflows remain active? Who can sign off on retirement/archive, and does Preview serve non-OCBC projects?
7. Can we confirm Agent-2 = Simstudio and Uptime = Kener, and explain the Mongo admin backend and repeated restart history? Which retirement conditions in RP 4–6 still apply?
8. Which final destinations should replace the conflicting notes for GlitchTip/Order/Dokku? Which current IP is OCBC actually whitelisting: .213 or Reserved IP 167.172.4.153?

## What this audit does not establish

- Original human ownership, current business need, or approval to retire an application.
- End-to-end authenticated app workflows, data correctness, external managed-DB connectivity, public TLS validity or a tested restore.
- Whether every enabled on-disk Nginx directive is already loaded by the running workers; configuration dumps/tests were compared with listeners and selected local requests.
- Historical migration completion or the intent of old containers/configs. Runtime status and configuration are point-in-time observations.
- Inventory completeness outside the five hosts. RD VPN 178.128.58.22, Neuropsychiatry 167.99.75.50, WPVIP/Vercel services and managed database administration were outside this SSH audit.

## Local endpoint results

These are root-path HTTPS HEAD observations on each server's loopback interface, using the intended Host/SNI. 200 indicates a response at that path; 302 indicates a redirect; 401/403 indicate an access-related response requiring context; 404 indicates that path was not found; 502 indicates a gateway/upstream error at that moment. None of these statuses establishes business usage.

| Server | Host/SNI | Local result | Collection time UTC |
| --- | --- | --- | --- |
| 128.199.104.112 | sentry.wearesection.com | status=200 remote_ip=127.0.0.1 time_seconds=0.020662 | 2026-12-03T10:29:34.481867Z |
| 128.199.104.112 | astaroar.ripplewerkz.co | status=200 remote_ip=127.0.0.1 time_seconds=0.083226 | 2026-12-03T10:29:34.481867Z |
| 128.199.104.112 | astaroardev.ripplewerkz.co | status=403 remote_ip=127.0.0.1 time_seconds=0.012779 | 2026-12-03T10:29:34.481867Z |
| 157.230.248.41 | order.wearesection.com | status=302 remote_ip=127.0.0.1 time_seconds=0.076016 | 2026-12-03T10:29:34.476211Z |
| 157.230.248.41 | auth.wearesection.com | status=302 remote_ip=127.0.0.1 time_seconds=0.105226 | 2026-12-03T10:29:34.476211Z |
| 157.230.248.41 | auth.ripplewerkz.co | status=302 remote_ip=127.0.0.1 time_seconds=0.118930 | 2026-12-03T10:29:34.476211Z |
| 157.230.248.41 | inventory.wearesection.com | status=302 remote_ip=127.0.0.1 time_seconds=0.172640 | 2026-12-03T10:29:34.476211Z |
| 157.230.248.41 | my.wiki.wearesection.com | status=200 remote_ip=127.0.0.1 time_seconds=0.050611 | 2026-12-03T10:29:34.476211Z |
| 157.230.248.41 | hotdesk.wearesection.com | status=404 remote_ip=127.0.0.1 time_seconds=0.022123 | 2026-12-03T10:29:34.476211Z |
| 157.230.248.41 | cfssff.com | status=200 remote_ip=127.0.0.1 time_seconds=0.017143 | 2026-12-03T10:29:34.476211Z |
| 188.166.188.213 | auth.wearesection.com | status=502 remote_ip=127.0.0.1 time_seconds=0.155 | 2026-12-03T10:29:48.985473Z |
| 188.166.188.213 | git.ext1.wearesection.com | status=403 remote_ip=127.0.0.1 time_seconds=0.099 | 2026-12-03T10:29:48.985473Z |
| 188.166.188.213 | promo-sg.cms.wearesection.com | status=200 remote_ip=127.0.0.1 time_seconds=0.304 | 2026-12-03T10:29:48.985473Z |
| 188.166.188.213 | ocbc.ext1.wearesection.com | status=401 remote_ip=127.0.0.1 time_seconds=0.092 | 2026-12-03T10:29:48.985473Z |
| 188.166.188.213 | workspace.cms.wearesection.com | status=302 remote_ip=127.0.0.1 time_seconds=0.199 | 2026-12-03T10:29:48.985473Z |
| 188.166.188.213 | preview.wearesection.com | status=200 remote_ip=127.0.0.1 time_seconds=0.092 | 2026-12-03T10:29:48.985473Z |
| 188.166.188.213 | tracker.cms.wearesection.com | status=200 remote_ip=127.0.0.1 time_seconds=0.170 | 2026-12-03T10:29:48.985473Z |
| 206.189.85.45 | vpn.wearesection.com | status=200 remote_ip=127.0.0.1 time_seconds=0.015270 | 2026-12-03T10:29:35.009082Z |
| 68.183.235.45 | agents.cms.wearesection.com | status=401 remote_ip=127.0.0.1 time_seconds=0.023165 | 2026-12-03T10:29:34.982048Z |
| 68.183.235.45 | agents-2.cms.wearesection.com | status=401 remote_ip=127.0.0.1 time_seconds=0.015552 | 2026-12-03T10:29:34.982048Z |
| 68.183.235.45 | uptime.cms.wearesection.com | status=401 remote_ip=127.0.0.1 time_seconds=0.018579 | 2026-12-03T10:29:34.982048Z |
| 68.183.235.45 | mongodb.cms2.wearesection.com | status=502 remote_ip=127.0.0.1 time_seconds=0.018650 | 2026-12-03T10:29:34.982048Z |

## Evidence index

| Evidence | Contents |
| --- | --- |
| [128.199.104.112-checks.json](live-audit-20261203/128.199.104.112-checks.json) | Local HTTP results, interface/memory snapshot and public/Reserved IP metadata |
| [128.199.104.112-packages.json](live-audit-20261203/128.199.104.112-packages.json) | Selected installed package names and versions |
| [128.199.104.112.json](live-audit-20261203/128.199.104.112.json) | OS, containers, selected metadata, services, listeners, Nginx directives, roots and capacity |
| [157.230.248.41-checks.json](live-audit-20261203/157.230.248.41-checks.json) | Local HTTP results, interface/memory snapshot and public/Reserved IP metadata |
| [157.230.248.41-followup.json](live-audit-20261203/157.230.248.41-followup.json) | Additional routing, DNS and selected non-secret dependencies |
| [157.230.248.41-packages.json](live-audit-20261203/157.230.248.41-packages.json) | Selected installed package names and versions |
| [157.230.248.41.json](live-audit-20261203/157.230.248.41.json) | OS, containers, selected metadata, services, listeners, Nginx directives, roots and capacity |
| [188.166.188.213-checks.json](live-audit-20261203/188.166.188.213-checks.json) | Local HTTP results, interface/memory snapshot and public/Reserved IP metadata |
| [188.166.188.213-followup.json](live-audit-20261203/188.166.188.213-followup.json) | Additional routing, DNS and selected non-secret dependencies |
| [188.166.188.213-packages.json](live-audit-20261203/188.166.188.213-packages.json) | Selected installed package names and versions |
| [188.166.188.213.json](live-audit-20261203/188.166.188.213.json) | OS, containers, selected metadata, services, listeners, Nginx directives, roots and capacity |
| [206.189.85.45-checks.json](live-audit-20261203/206.189.85.45-checks.json) | Local HTTP results, interface/memory snapshot and public/Reserved IP metadata |
| [206.189.85.45-packages.json](live-audit-20261203/206.189.85.45-packages.json) | Selected installed package names and versions |
| [206.189.85.45.json](live-audit-20261203/206.189.85.45.json) | OS, containers, selected metadata, services, listeners, Nginx directives, roots and capacity |
| [68.183.235.45-checks.json](live-audit-20261203/68.183.235.45-checks.json) | Local HTTP results, interface/memory snapshot and public/Reserved IP metadata |
| [68.183.235.45-followup.json](live-audit-20261203/68.183.235.45-followup.json) | Additional routing, DNS and selected non-secret dependencies |
| [68.183.235.45-mongo-recheck.json](live-audit-20261203/68.183.235.45-mongo-recheck.json) | Mongo admin recheck and Docker restart counter |
| [68.183.235.45-packages.json](live-audit-20261203/68.183.235.45-packages.json) | Selected installed package names and versions |
| [68.183.235.45.json](live-audit-20261203/68.183.235.45.json) | OS, containers, selected metadata, services, listeners, Nginx directives, roots and capacity |
