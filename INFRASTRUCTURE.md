diff --git a/INFRASTRUCTURE.md b/INFRASTRUCTURE.md
new file mode 100644
index 0000000..e69de29
--- /dev/null
+++ b/INFRASTRUCTURE.md
@@ -0,0 +1,42 @@
+# Infrastructure Inventory (Issue #75)
+
+This file tracks the infrastructure assets referenced in the "Incubator Infrastructure" bounty.
+It is documentation only — no code changes are required for this issue.
+
+| Asset | Owner / Registrar | Renewal Due | Status |
+|---|---|---|---|
+| dashdevs.org (domain) | Cloudflare | annual | active |
+| dashincubator.app (domain + hosting) | — | TBD | active |
+| dashevo.io (domain + hosting) | — | TBD | active |
+| dashmachine.net (domain + hosting) | — | TBD | active |
+| discuss.dashdevs.org (hosting) | — | TBD | **candidate for decommission** |
+| DashPlatform Landing Page (domain + hosting) | — | TBD | active |
+| DashPayJS Onboarding (domain + hosting) | — | TBD | active |
+| DashDapps (domain + hosting) | — | TBD | active |
+| EvoNet Masternode (community) | — | n/a | active |
+| Trello Business Class | — | monthly | active |
+
+## Operational runbook
+
+1. **Domain renewals**: enable auto-renew and verify registrar contact email quarterly.
+2. **DashDNS/records**: all records managed through Cloudflare (dashdevs.org); verify
+   `discuss.` subdomain before removing — confirm no active consumers first.
+3. **Hosting**: keep each site on a monitored host; add uptime checks for all production URLs.
+4. **Decommission checklist** (for redundant assets like discuss.dashdevs.org):
+   - archive content,
+   - post redirect (301) to the replacement,
+   - wait 30 days,
+   - remove DNS records,
+   - cancel hosting subscription.
+
+## Linked tasks
+
+- #621, #622 (production) — done
+- #623 (concept) — done
+- #624 (specification) — done
