# Second Brain — Setup Guide

Vault location: `C:\Users\eburk\OneDrive\SecondBrain`

## Step 1: Open this vault in Obsidian

File → Open vault → select this folder.

## Step 2: Install community plugins

Settings → Community plugins → Turn off safe mode → Browse

Install in this order:

| Plugin | Search Term | Purpose |
|---|---|---|
| **Templater** | Templater | Dynamic templates with date injection |
| **Dataview** | Dataview | Live queries (finance dashboard, project lists) |
| **QuickAdd** | QuickAdd | One-keystroke capture to Inbox |
| **Periodic Notes** | Periodic Notes | Weekly/monthly note generation |
| **Obsidian Git** | Obsidian Git | Auto-backup to GitHub |
| **Omnisearch** | Omnisearch | Full-text search including PDFs |
| **Advanced Tables** | Advanced Tables | Easy Markdown table editing |

## Step 3: Configure Templater

Settings → Templater:
- Template folder: `99 Meta/Templates`
- Enable "Trigger Templater on new file creation": ON
- Set hotkey for "Open Insert Template modal": suggest `Ctrl+T`

## Step 4: Configure Periodic Notes

Settings → Periodic Notes:
- Daily notes: ON, template `99 Meta/Templates/daily`, folder `60 Journals/Daily`, format `YYYY-MM-DD`
- Weekly notes: ON, template `99 Meta/Templates/weekly`, folder `60 Journals/Weekly`, format `YYYY-[W]WW`

## Step 5: Configure QuickAdd

Settings → QuickAdd → Add choice → "Capture":
- Name: Quick capture
- Capture to: `00 Inbox/{{DATE:YYYY-MM-DD}}-inbox.md`
- Set hotkey: `Ctrl+Q`

## Step 6: Configure Obsidian Git

Settings → Obsidian Git:
- Auto-pull on startup: ON
- Auto-backup (commit + push): every 10 minutes
- First run: open terminal in vault folder → `git init` → create private GitHub repo → add remote → push

```bash
cd "C:\Users\eburk\OneDrive\SecondBrain"
git init
git remote add origin https://github.com/YOUR-USERNAME/second-brain.git
git add .
git commit -m "feat: initial vault structure"
git push -u origin main
```

## Step 7: Configure Graph View

Settings → Graph view:
- Enable groups:
  - `path:00 Inbox` → color: yellow
  - `path:10 Projects` → color: blue
  - `path:20 Areas` → color: green
  - `path:30 Resources` → color: purple
  - `path:50 Zettelkasten` → color: orange

## Step 8: Start your first daily note

Press `Ctrl+T` → select `daily` template — or use the Periodic Notes calendar icon in the left sidebar.

## Step 9: Fill in Finance Hub (Week 3)

Start with:
1. `20 Areas/22 Finance/accounts.md` — list all accounts (last-4 only)
2. `20 Areas/22 Finance/insurance.md` — all active policies
3. `20 Areas/22 Finance/budget.md` — income and fixed expenses
4. `20 Areas/25 Home/documents.md` — where physical docs live
5. Update `20 Areas/22 Finance/_dashboard.md` with real net worth numbers

---

## Vault Structure Reference

```
00 Inbox/          ← everything lands here first, process daily
10 Projects/       ← active work with deadlines
20 Areas/          ← ongoing life responsibilities
  21 Health/
  22 Finance/      ← ★ LIFE FINANCE HUB
  23 Career/
  24 Relationships/
  25 Home/
30 Resources/      ← evergreen reference notes
40 Archives/       ← completed and closed
50 Zettelkasten/   ← atomic ideas, heavily linked
60 Journals/       ← daily, weekly, annual reviews
99 Meta/           ← templates, MOCs
```

Start at: [[99 Meta/MOCs/home|Home MOC]]
