# Outline Self Hosted Deployment Plan

Section SG and MY  |  Implementation owner DevOps

## 1 Deployment objective

Deploy a new Outline instance at https://sg.wiki.wearesection.com for SG and Section MY users on the existing Section Apps server, 157.230.248.41. Follow the standard Outline edition and core functionality of https://my.wiki.wearesection.com. Use one new workspace and a separate database. The first milestone is a working platform ready for review before content migration.

### Proposed deployment

| Component | Deployment decision |
| --- | --- |
| Application | New Compose project section-outline-sg, managed through Dockhand; pin the Outline image version or digest. |
| Database and cache | Dedicated PostgreSQL database, user and container; dedicated Redis service on a private Docker network. |
| Persistent files | Separate database and uploads directories under /mnt/internal_tools_data/section-outline-sg. |
| Domain and proxy | Existing CloudPanel/Nginx provides HTTPS and WebSocket proxying to a new loopback-only application port. |
| Sign in | Existing Authentik installation with a new OIDC application/provider and policies for the intended SG and MY users. |
| Recovery | Existing weekly DigitalOcean Droplet backups, plus confirmed backup coverage for the separate data Volume containing database and uploads, with a tested restore. |

### Request flow

SG and MY users → sg.wiki.wearesection.com → existing Nginx HTTPS proxy → 127.0.0.1:<new port> → new Outline service → dedicated PostgreSQL, Redis and uploads.

### Scope boundary

This deployment delivers the application, login, domain, persistent storage, backup and operating instructions. Content export/import and cloud subscription cancellation follow platform acceptance and remain with IT / workspace owner, with DevOps support as needed.

Preserve my.wiki.wearesection.com and wiki.gravitas.my. The existing container named outline_SG serves a current wiki; it must not be reused for this deployment. No existing wiki upgrade, data move or server cleanup is included.

## 2 Preconditions before deployment

SSH access is available. Complete capacity and configuration checks before applying the new stack. Obtain the outstanding IT inputs listed below.

### Confirm the shared host can support the new stack

The server check found 4 CPU cores, 7.8 GiB RAM with about 2.8 GiB available, 28 GB free on root and 76 GB free on the mounted data disk. Swap usage was about 7.5 GiB of 12 GiB. These are point-in-time measurements; review peak memory use and swap activity before assigning a resource budget. Reserve space for images, logs, backups and wiki data. Resolve insufficient capacity before rollout.

Verify that /mnt/internal_tools_data is the intended mounted disk, survives restart and has correct ownership. Configure a mount check that blocks the new stack from starting when the disk is unavailable. Database and uploads go on this disk; Docker images and logs still consume root disk space.

### Required from IT

- DNS: create sg.wiki.wearesection.com or provide permission to manage its DNS record.

- SSO: provide rights to configure the new Authentik application, or have IT configure it; confirm allowed SG/MY groups and supply test accounts and the workspace administrator.

- Backup: confirm how the Volume containing the new database and uploads will be backed up; existing Droplet backups do not include this Volume.

- If needed: repository write access. Confirm availability before requesting new access.

### Prepare deployment configuration

DevOps prepares the Docker Compose and application configuration for the new Outline instance, including database, storage, SSO and reverse proxy settings. Keep the configuration separate from the existing wiki.

## 3 Deployment sequence

### Step 1 Capture the existing service baseline

Record the current routing and HTTP/TLS responses for both existing wiki domains. Identify their Compose project, networks, ports and data mounts so changes can be confined to the new deployment. Save the proxy configuration before adding the new site.

### Step 2 Start the isolated application stack

Create the new data directories with the ownership required by the selected images. Match the PostgreSQL data mount to its image version and add the data-disk startup guard. Create the new private network and validate the Compose configuration before starting PostgreSQL, Redis and Outline.

Bind only the new application port to 127.0.0.1; do not publish PostgreSQL or Redis. Check service health and logs, then verify database connections, workspace identity and uploads paths. No service may connect to the existing wiki database or mount its uploads.

### Step 3 Configure the new domain and HTTPS

Point sg.wiki.wearesection.com to the verified serving IP. Create a separate CloudPanel/Nginx site and certificate, proxying to the new local application port with WebSocket support and the required forwarded headers. Align upload limits between Outline and Nginx.

Validate Nginx configuration before reload. Verify HTTPS, certificate renewal setup, canonical URL and redirects. Recheck both existing domains immediately after the proxy change.

### Step 4 Enable controlled sign in

Create a dedicated Authentik OIDC application/provider and confirm the callback for the selected Outline version; the planned callback is https://sg.wiki.wearesection.com/auth/oidc.callback. Configure issuer/discovery and client credentials, and restrict access to the intended SG and MY groups.

Complete workspace bootstrap with the designated administrator before opening access to the wider group. Test sign in and sign out with authorized accounts and rejection of an unrelated account.

### Step 5 Prove persistence and recovery

Create sample documents and attachments. Restart only the new services and confirm that content remains available. Keep the existing weekly DigitalOcean Droplet backup. Confirm and implement backup coverage for the separate data Volume, including the new database and uploads. Coordinate database and file backups so they can be restored consistently.

Restore a backup into an isolated temporary environment. Verify sign in configuration, sample documents and attachments without sending live notifications or exposing the test instance to normal users. Record the result and restore time.

### Step 6 Run acceptance and hand over

Complete the checks on the next page, record the deployed versions and operating details, and provide the workspace owner the URL with administrator access arranged securely. Open general access only after the platform checks pass.

## 4 Acceptance and delivery

### Acceptance checklist

- Domain and HTTPS work at sg.wiki.wearesection.com without redirect loops; WebSocket collaboration works and the backend port is not publicly accessible.

- Representative SG and MY users can sign in and sign out. An unrelated account is denied, the intended administrator owns the workspace and document permissions behave as expected.

- Users can create, edit and search documents, upload/download attachments and collaborate from two sessions.

- The new workspace uses its dedicated database and uploads storage. Content survives a restart of the new services.

- Backup coverage for the data Volume is confirmed, a backup has completed and an isolated restore recovers documents and attachments successfully.

- Both existing wiki endpoints retain their baseline routing and responses. No existing application data or SSO provider has been repurposed.

### Handover package

Deliver the URL, administrator assignment, image versions, Compose/configuration location, storage paths and a short runbook covering start/stop, logs, backup, restore and upgrades. Record the backup destination, retention, failure notification recipient and service owner. Keep credentials and keys in the protected location, outside this document.

DigitalOcean Droplet backups are already enabled weekly. They do not include the attached data Volume. Confirm the Volume backup method, schedule and retention before handover, and verify recovery through a restore test.

### Rollback if deployment fails

Restrict access to the new site and stop only section-outline-sg. Revert only the new proxy, DNS or OIDC changes as needed; preserve new data and logs for diagnosis. Existing wikis and the cloud workspace remain available.

If the new instance already contains user writes, capture a coordinated backup first. Outline can apply database migrations at startup, so changing back to an older image alone is not a reliable rollback. Restore matching database, uploads and configuration when required.

### Responsibilities

DevOps owns deployment, backup/restore validation and handover. IT provides the outstanding access and inputs; the workspace owner confirms users and performs acceptance.

Deployment is complete when the acceptance checks pass and the workspace owner receives the platform for review. Content migration is a separate next activity.

### Implementation references

Outline Docker deployment and version pinning: https://docs.getoutline.com/s/hosting/doc/docker-7pfeLP5a8t

Outline OIDC configuration: https://docs.getoutline.com/s/hosting/doc/oidc-8CPBm6uC0I
