# Contract Intelligence · ذكاء العقود

What happens after a contract is signed. A bilingual (Arabic-first) workspace that reads signed contracts, links every customer contract to the vendor contract behind it, counts deadlines from the clause that actually binds (Arabic text, Hijri dates), and turns each risk into a decision with an owner.

**Live:** https://contract-intelligence-ksa.vercel.app

The portfolio inside is fictional: 16 contracts of an invented Riyadh managed-services company. Sign in as one of three roles (Legal, Procurement, CFO); the workspace state stays in your browser.

## What you can do

- **Today:** each role opens on the decisions waiting for them, with the clause text side by side in Arabic and English. A decision one role makes shows up on the next role's screen.
- **Renewals:** notice windows for the next 180 days, on both calendars.
- **Dependencies & Risk:** where a customer was promised more than the vendor backs, an outage scenario in riyals, and the Legal review queue.
- **Contracts:** the register, with archive, restore and duplicate flags.
- **Clause search:** ask in Arabic or English; the answer is a set of filters you can edit, with the matching words highlighted.
- **Upload:** add PDFs; the AI reads them and the system links them to the rest. Two sample contracts are in `app/public/samples/`.

AI finds and extracts; money and dates come from tested rules.

## Run it

```bash
cd app
npm install
npm run dev      # http://127.0.0.1:3030
npm run test:all # unit tests
npm run test:e2e # browser tests
```

AI features need provider keys in `app/.env.local` (see `app/README.md`). Without them the app falls back to plain rules and says so.
