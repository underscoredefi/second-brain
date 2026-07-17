---
updated: 2026-05-16
tags:
  - finance/dashboard
---

# 💰 Finance Dashboard

## Net Worth Snapshot

Update this table monthly. Copy a row to `60 Journals/Annual-Review/2026.md` each Dec 31.

| Category | Account | Institution | Value | As Of |
|---|---|---|---|---|
| Asset | Checking | | $0 | 2026-05 |
| Asset | Savings | | $0 | 2026-05 |
| Asset | 401(k) | | $0 | 2026-05 |
| Asset | Brokerage | | $0 | 2026-05 |
| Asset | Home Equity | | $0 | 2026-05 |
| Liability | Mortgage | | $0 | 2026-05 |
| Liability | Auto Loan | | $0 | 2026-05 |
| Liability | Credit Cards | | $0 | 2026-05 |
| **Net Worth** | | | **$0** | **2026-05** |

---

## 📋 Active Insurance Policies

```dataview
TABLE premium, renewal, provider, coverage
FROM "20 Areas/22 Finance"
WHERE tags AND contains(tags, "finance/insurance")
SORT renewal ASC
```

---

## 🔔 Upcoming Financial Tasks

```tasks
path includes 20 Areas/22 Finance
not done
due before 2026-08-16
```

---

## 📁 Major Purchases (Warranty Tracker)

```dataview
TABLE purchase-date, warranty-expires, cost, retailer
FROM "20 Areas/22 Finance/major-purchases"
WHERE warranty-expires > date(today)
SORT warranty-expires ASC
```

---

## 🗓️ Annual Tax Checklist

- [ ] W-2s collected
- [ ] 1099s collected
- [ ] Charitable deductions documented
- [ ] HSA contributions confirmed
- [ ] Prior year return filed to `taxes/YYYY/`

---

## 🔗 Quick Links

- [[accounts]] — All accounts with institutions and last-4
- [[budget]] — Monthly income vs. expenses
- [[insurance]] — All policies
- [[20 Areas/25 Home/documents|documents]] — Where physical docs live
