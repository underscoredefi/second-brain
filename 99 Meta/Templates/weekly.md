---
week: <% tp.date.now("YYYY-[W]WW") %>
date-start: <% tp.date.now("YYYY-MM-DD", 0, "YYYY-MM-DD", 1) %>
tags:
  - journal/weekly
---

## 🗓️ Week in Review

### What moved forward?


### What stalled and why?


### What surprised me?


## 📋 Projects Status
```dataview
TABLE status, file.mtime AS "Last Updated"
FROM "10 Projects"
WHERE status = "active"
SORT file.mtime DESC
```

## 💰 Finance Check
- [ ] Review budget actuals
- [ ] Log any major expenses
- [ ] Check upcoming bill due dates

## 🎯 Next Week Priorities
1. 
2. 
3. 

## 📥 Inbox Cleared?
- [ ] 00 Inbox is empty
