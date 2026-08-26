diff --git a/INFRASTRUCTURE.md b/INFRASTRUCTURE.md
new file mode 100644
index 0000000..e1a2b3c
--- /dev/null
+++ b/INFRASTRUCTURE.md
@@ -0,0 +1,162 @@
+# Incubator Infrastructure
+
+Tracking document for domain renewals, hosting, and associated infrastructure.
+
+Reference: [GitHub Issue #1854](https://github.com/dashtesting/migration1/issues/1854)
+
+---
+
+## Infrastructure Inventory
+
+| # | Item | Domain / Resource | Status | Owner | Renewal Date | Notes |
+|---|------|-------------------|--------|-------|--------------|-------|
+| 1 | Community EvoNet Masternode | — | ☐ Pending | — | — | Masternode hosting for EvoNet community testing |
+| 2 | Trello Business Class | — | ☐ Pending | — | — | Project management subscription |
+| 3 | dashdevs.org | dashdevs.org | ☐ Pending | — | — | Domain + Cloudflare DNS/proxy |
+| 4 | dashincubator.app | dashincubator.app | ☐ Pending | — | — | Domain + hosting |
+| 5 | dashevo.io | dashevo.io | ☐ Pending | — | — | Domain + hosting |
+| 6 | dashmachine.net | dashmachine.net | ☐ Pending | — | — | Domain + hosting |
+| 7 | discuss.dashdevs.org | discuss.dashdevs.org | ⚠ Review | — | — | Hosting — **possibly redundant**, needs confirmation |
+| 8 | DashPlatform Landing Page | (TBD) | ☐ Pending | — | — | Domain + hosting |
+| 9 | DashPayJS Onboarding | (TBD) | ☐ Pending | — | — | Domain + hosting |
+| 10 | DashDapps | (TBD) | ☐ Pending | — | — | Domain + hosting |
+
+---
+
+## Domain Registrar
+
+| Registrar | Domains | Auto-Renew | Notes |
+|-----------|---------|------------|-------|
+| (TBD) | dashdevs.org, dashincubator.app, dashevo.io, dashmachine.net | ☐ | Set up auto-renew for all domains |
+
+---
+
+## DNS / CDN
+
+| Provider | Domain | Plan | Notes |
+|----------|--------|------|-------|
+| Cloudflare | dashdevs.org | (TBD) | DNS + proxy enabled |
+| Cloudflare | (others?) | (TBD) | Evaluate Cloudflare for all domains |
+
+---
+
+## Hosting
+
+| Resource | Provider | Plan | Monthly Cost | Notes |
+|----------|----------|------|-------------|-------|
+| Community EvoNet Masternode | (TBD) | (TBD) | (TBD) | VPS or dedicated for masternode |
+| dashincubator.app hosting | (TBD) | (TBD) | (TBD) | Static site or app hosting |
+| dashevo.io hosting | (TBD) | (TBD) | (TBD) | Platform documentation/API |
+| dashmachine.net hosting | (TBD) | (TBD) | (TBD) | Dashboard/machine interface |
+| discuss.dashdevs.org hosting | (TBD) | (TBD) | (TBD) | **Review: possibly redundant** — confirm before renewing |
+| DashPlatform Landing Page hosting | (TBD) | (TBD) | (TBD) | Marketing/landing page |
+| DashPayJS Onboarding hosting | (TBD) | (TBD) | (TBD) | Onboarding flow app |
+| DashDapps hosting | (TBD) | (TBD) | (TBD) | DApp directory/portal |
+
+---
+
+## Task Breakdown
+
+### Concept Tasks
+
+- [ ] Audit all existing domain registrations and expiry dates
+- [ ] Audit all existing hosting arrangements and costs
+- [ ] Confirm whether `discuss.dashdevs.org` is still needed or can be deprecated
+- [ ] Identify domain registrar to consolidate registrations
+- [ ] Decide on DNS/CDN strategy (Cloudflare for all or mixed)
+
+### Specification Tasks
+
+- [ ] Define hosting requirements for each resource (bandwidth, storage, compute)
+- [ ] Define SSL/TLS certificate strategy (Cloudflare edge certs, Let's Encrypt, or both)
+- [ ] Define backup and monitoring strategy for hosted resources
+- [ ] Define access-control policy for DNS and hosting dashboards
+- [ ] Specify cost ceiling / budget for monthly infrastructure spend
+- [ ] Document DNS record schema for each domain (A, CNAME, MX, TXT, etc.)
+
+### Production Tasks
+
+- [ ] Register or transfer all domains to chosen registrar
+- [ ] Configure Cloudflare DNS for dashdevs.org
+- [ ] Provision VPS / hosting for Community EvoNet Masternode
+- [ ] Provision hosting for dashincubator.app
+- [ ] Provision hosting for dashevo.io
+- [ ] Provision hosting for dashmachine.net
+- [ ] Confirm fate of discuss.dashdevs.org (keep / shut down)
+- [ ] Provision hosting for DashPlatform Landing Page
+- [ ] Provision hosting for DashPayJS Onboarding
+- [ ] Provision hosting for DashDapps
+- [ ] Set up Trello Business Class subscription
+- [ ] Enable auto-renew on all domains
+- [ ] Configure monitoring / uptime alerts for all hosted services
+- [ ] Document credentials and access in a secure password manager
+- [ ] Create on-call / incident-response runbook for infrastructure outages
+
+---
+
+## Action Items (Immediate)
+
+1. **discuss.dashdevs.org** — Investigate whether this subdomain is still in use. If not, cancel hosting to reduce cost.
+2. **Domain expiry audit** — Pull WHOIS / registrar data for every domain and populate the "Renewal Date" column above.
+3. **Consolidate registrar** — Moving all domains to a single registrar simplifies renewal management and reduces risk of lapses.
+4. **Cloudflare audit** — Confirm which domains are already behind Cloudflare and which need to be added.
+
+---
+
+## Changelog
+
+| Date | Author | Change |
+|------|--------|--------|
+| (initial) | Issue #1854 | Created infrastructure tracking document from Trello import |
