---
tags:
  - moc
---

# 🗺️ Map of Content — Home

Entry point to everything in this vault.

## Life Areas
- [[20 Areas/21 Health/_dashboard|Health Dashboard]]
- [[20 Areas/22 Finance/_dashboard|Finance Dashboard]]
- [[20 Areas/23 Career/_dashboard|Career Dashboard]]
- [[20 Areas/25 Home/documents|Important Documents]]
- [[20 Areas/25 Home/maintenance-log|Home Maintenance]]
- [[20 Areas/25 Home/utilities|Utilities]]

## Finance Quick Links
- [[20 Areas/22 Finance/accounts|All Accounts]]
- [[20 Areas/22 Finance/budget|Budget]]
- [[20 Areas/22 Finance/insurance|Insurance Policies]]
- [[20 Areas/22 Finance/taxes/2026/checklist|2026 Tax Checklist]]

## Active Projects
```dataview
TABLE status, file.mtime AS "Updated"
FROM "10 Projects"
WHERE status = "active"
SORT file.mtime DESC
```

## Recent Notes
```dataview
TABLE file.mtime AS "Modified"
FROM ""
WHERE file.mtime > date(today) - dur(7 days)
SORT file.mtime DESC
LIMIT 15
```

## Resources
- [[30 Resources/investing/]]
- [[30 Resources/insurance/]]
- [[30 Resources/legal/]]
- [[30 Resources/tech/]]
