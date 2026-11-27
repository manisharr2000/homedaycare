---
name: daycare-site-audit
description: Audit the Little Sprouts daycare website for release readiness, accessibility, performance, SEO, privacy, and conversion gaps. Use when asked to assess site quality or identify enhancements.
---

# Daycare site audit

1. Read `CLAUDE.md`, `README.md`, `package.json`, and the relevant Vue, CSS, and deployment files before drawing conclusions.
2. Verify behavior and claims from the source. Treat licensing, caregiver ratios, capacity, hours, location, pricing, and safety details as unverified unless the owner confirms them.
3. Check the tour form's actual submission behavior and whether any family or child data is collected, stored, or transmitted.
4. Review keyboard and screen-reader access, responsive behavior, image alternatives, focus states, and reduced-motion handling.
5. Review initial-load performance, image and video delivery, external dependencies, caching, and static-container deployment.
6. Check page metadata, crawlability, and social-sharing metadata without inventing a business location or contact details.
7. Run `npm run build` when asked for validation or when making a release-readiness assessment. Do not claim linting or automated tests exist unless the project adds them.
8. Return prioritized findings with file locations, evidence, impact, and recommended next steps. Separate must-fix launch blockers from optional enhancements; do not edit files unless separately asked.
