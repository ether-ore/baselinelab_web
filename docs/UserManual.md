# BaselineLab User Manual

*Version 0.1 (beta) — for Mac, iPad, and iPhone*

---

## 1. Welcome

BaselineLab answers one question: **will you have the money you need, when you need it?**

You import your bank and card statements, and BaselineLab learns your financial rhythm — what comes in, what goes out, what repeats, and how money moves between your accounts. Then it projects every account forward, day by day, up to five years, and tells you the two things that matter:

- **When** your money will run short, and
- **How much** more you'll need by that date.

A few principles shape everything in the app:

- **Local-first.** Your data lives on your device. If you're signed in to iCloud, it syncs privately across your Mac, iPad, and iPhone through your personal iCloud account — never through anyone else's servers.
- **Forward-looking.** Most finance apps tell you what you spent. BaselineLab's center of gravity is the *future*: the forecast and its warnings.
- **Deliberately honest.** Projected income must prove itself (a repeating pattern, or something you explicitly plan). Projected spending is assumed to continue at your recent average. That makes the forecast slightly pessimistic by design — it will warn you early, never late.

![The Dashboard](manual-images/01-dashboard.png)

---

## 2. First launch

There is no setup wizard — the app opens straight onto the **Dashboard** with an empty sidebar. Your first-run path is:

1. **Add your accounts** (section 4).
2. **Import statements** into them (section 5).
3. **Review what the app detected** — recurring bills and income (section 6), transfer matches (section 8).
4. **Set up your rules** — card autopay, transfers, thresholds (section 10).
5. **Read the Forecast and Money Map** (sections 11–12).

### iCloud

If you're signed in to iCloud, sync is automatic — there's nothing to configure. If not, a yellow banner appears at the top of the window:

> **iCloud is not signed in** — *Your data is local-only on this device until you sign in to iCloud.*

Everything still works; you just won't have cross-device sync or the iCloud copy of your data. Other banner variants ("restricted", "sync unavailable") mean the same thing: the app is running locally.

### The window

- The **sidebar** lists three views — **Dashboard**, **Forecast**, **Money Map** — followed by your **Deposit Accounts** and **Credit Cards** with live balances.
- On the Mac, the **toolbar** (top right) holds seven buttons: **Import**, **Add Account**, **Recurring**, **Future Events**, **Forecast**, **Inbox**, and **Settings**. Hover any of them for a description.
- On **iPad and iPhone**, those same actions live in the **⋯ menu** at the top of the sidebar.
- **This manual** is always one click away: **Help → BaselineLab User Manual** (⌘?) on the Mac, or **User Manual** in the ⋯ menu on iPad and iPhone. It opens the latest version at baselinelab.app.

### On iPad and iPhone

Everything in this manual works on all three platforms — same data, kept in sync through iCloud. The iPad is a full peer of the Mac. The iPhone is the pocket companion: check the Dashboard and Forecast, review accounts, and import statements anywhere (share a downloaded file straight to BaselineLab — see section 5). The one thing genuinely better done on a bigger screen is *teaching* a new PDF statement layout; once taught anywhere, it imports automatically everywhere.

**Turn the iPhone sideways** for more room: the Forecast chart and its day details sit side by side, the Dashboard's account totals line up in one row, and the Money Map shows nearly every column at once.

![Money Map on iPhone, in landscape](manual-images/15-iphone-money-map.png)

---

## 3. The Dashboard

The Dashboard is the at-a-glance overview:

- **Accounts tiles** — *Total Deposits* (all checking + savings), *Total Card Debt* (what you owe across cards, always shown as a positive number), and *Net Cash* (deposits − debt).
- **Next 30 Days — Total Cash** — a chart of your projected combined cash. Green above zero, red below.
- **Upcoming — Next 30 Days** — a dated list of every projected event in the next month: recurring bills and income, future events you've planned, and card payments, with a net inflow/outflow total at the bottom.

If the forecast projects trouble, an orange **shortfall banner** appears above every screen:

> **N projected shortfalls in the next 90 days — open Forecast to review**

followed by the first few, each as a date, an amount, and the account. **The banner is a button** — click it to jump to the Forecast. This banner is the app tapping you on the shoulder; section 11 explains how to read what it's telling you.

---

## 4. Accounts

### Adding an account

Click **Add Account** in the toolbar.

![Account form — deposit account](manual-images/02-account-form-deposit.png)

- **Name / Institution / Type** — type is *Checking*, *Savings*, or *Credit Card*.
- **Balance** — this is the **anchor balance**, the single most important number you'll enter:
  - For a deposit account: your balance right now.
  - For a credit card: **what you owe right now, entered as a positive number.**
- **Balance as of** — the date that balance was true.

The anchor is the fixed point every projection hangs from. Imports only affect the displayed balance for transactions dated *after* the anchor date — older transactions become history without disturbing the number you anchored.

- **Shortfall threshold** (deposit accounts only) — the floor you never want this account to drop below. Days where the projection falls under it are flagged, and — once you know about the cash pool (section 10) — this is also the level other accounts will top this one up to. Defaults to $0.

Two more sections appear depending on account type — **Payment behavior** for cards and **Transfer behavior** for deposit accounts. They're the heart of the "mappings" and get their own section (10). You can skip them while first setting up and come back.

### The account page

Click any account in the sidebar:

![Account detail](manual-images/03-account-detail.png)

- The big number is the current balance (for cards: **amount owed**, red when nonzero).
- An info panel shows institution, type, anchor balance and date, threshold, and creation date.
- Below the divider: every transaction, with a **search field** and a **Sort** menu (Date/Amount, ascending/descending). Each row can carry badges:
  - **FITID** — carries the bank's unique transaction ID (best-quality dedup)
  - **Recurring** — belongs to a detected recurring series
  - **Transfer** — linked to its matching transaction in another account
  - **QFX / CSV / …** — the file format it was imported from
- Right-click any transaction for **"Link to transfer…"** / **"Unlink transfer"** (section 8).
- **Edit** (top right) reopens the account form.

To **delete** an account, swipe left on it in the sidebar. Deleting removes the account *and all its transactions* — the app asks first, and it cannot be undone.

---

## 5. Importing statements

Click **Import** (enabled once at least one account exists). The import flow takes over the main area of the window — the sidebar stays put — so there's room to see what you're doing; on iPhone it opens full-screen.

![Import picker](manual-images/04-import-picker.png)

1. Pick the **target account**.
2. Click **Choose file(s)…** — you can select several files at once; they all import into that account as one batch.

**Supported formats:** QFX, OFX, QBO, CSV, TSV — and PDF statements. Prefer QFX/OFX when offered (it carries the bank's own transaction IDs, which gives the strongest duplicate protection). Several banks' PDF statements are read natively, and any format BaselineLab can't read automatically can be *taught* — see "When a file needs help" below.

### Share to BaselineLab

You don't have to start from inside the app. Any statement file can be **sent to BaselineLab from wherever you downloaded it**:

- **iPhone / iPad** — in Safari, Mail, or the Files app, tap the share button and choose **BaselineLab** (it appears in the app row for statement files).
- **Mac** — right-click the file in Finder → **Open With → BaselineLab**, or drop it on the app's Dock icon.

The app opens (or comes forward) with the file listed under **Received files** — pick the target account, tap **Import received file(s)**, and it runs through the exact same preview and duplicate checks as any other import. Saved mappings apply here too, so a statement format you've taught once imports from a share with zero extra steps — download on your phone, share, done.

### The preview

Nothing is written until you approve. The preview shows a summary (date range, total rows, clean vs duplicates), any parser warnings, and every transaction with a classification:

![Import preview](manual-images/05-import-preview.png)

- **New** (green) — will be inserted.
- **Exact match / Exact match (FITID)** — already in the database; defaults to *skip*.
- **Same date + amount as existing — likely duplicate** (orange) — defaults to *skip*.
- **Near match** (orange) — similar but not identical; defaults to *insert*.

Every row has a checkbox — override any decision by clicking it. If you've imported this exact file before, a notice says so (per-row dedup still protects you if you proceed). Then click **Import N** and confirm.

### What happens automatically after an import

Three things run on every import, with no action needed from you:

1. **Transfer linking** — unambiguous cross-account pairs (like a card payment leaving checking and arriving on the card) are linked automatically. Ambiguous ones go to the **Inbox** for your review.
2. **Recurring detection** — repeating patterns become recurring series (section 6).
3. **Future-event reconciliation** — if an imported transaction matches a future event you'd planned (within 3 days and $1 or 1%), the event is marked reconciled so it isn't double-counted.

Made a mistake? Every import can be undone — see "Fixing an import that went wrong" below.

### Fixing an import that went wrong

Every import is recorded in **Settings → Import history**: one entry per file, showing the file name, the account it went into, the format, how many transactions it added, and when. Each entry has an **Undo** button. Undo removes *exactly* the transactions that import added — nothing else — and the account's anchor balance is untouched.

**Imported into the wrong account** (the most common slip — you picked *Savings* when you meant *Checking*):

1. Open **Settings → Import history** and find the entry — the account name on it will be the wrong one.
2. Tap **Undo**, then confirm. The transactions disappear from the wrong account. If any of them had been auto-linked to transfers in your other accounts, those links are cleared automatically so the other side is free to pair again.
3. Click **Import**, choose the **correct** account, and pick the same file again. It previews and imports as if for the first time, and transfer linking re-pairs anything that belongs together.

That's it — no cleanup afterward. If a transfer doesn't re-pair on its own, check the **Inbox**, or right-click the transaction → **Link to transfer…**.

**Imported the wrong file** — same fix: Undo its entry in Import history.

**Imported a statement you'd already imported** — usually nothing to fix: the preview marks rows already in the database as duplicates and skips them by default, and a banner warns *"This file has been imported before."* If duplicates did get in (for example the same month imported once as a PDF and once as a QFX), use **Settings → Find cross-format duplicates…** (see Troubleshooting).

**A real transaction is missing** (it was skipped as a "likely duplicate" — two genuine $3.99 charges on the same day look alike): import the same statement file again into the same account. Everything already present defaults to *skip*; find the missing row, tick it to insert, and import. Only that one row is added.

**A saved mapping read a file wrong** (dates swapped, amounts flipped, rows missing): Undo the import, delete the mapping in **Settings → Saved import mappings**, then import the file again — the field mapper opens and you can teach it correctly.

**Starting over completely** — **Settings → Danger zone → Delete all imported data** removes every imported transaction and the whole import history, but keeps your accounts and their anchor balances. This one can't be undone; prefer per-import Undo whenever you can.

### When a file needs help — the field mapper

Banks invent file layouts faster than any app can hard-code them. When BaselineLab can't read a file automatically — unrecognized CSV columns, a nonstandard OFX layout, an unknown bank's PDF — it doesn't give up: it opens the **field mapper** so you can point out the fields once. You teach each bank's format one time; after that it imports automatically, on every device.

**Start to finish, for a statement BaselineLab doesn't recognize:**

1. **Check for a better format first.** Most banks offer a download in QFX, OFX, or QBO ("Quicken" or "QuickBooks" format) — these import with no mapping at all and carry the bank's own transaction IDs. CSV is next best. Use PDF when it's all your bank offers.
2. **Import it as usual** — **Import**, pick the account, choose the file (or share it to BaselineLab).
3. **The mapper opens.** With a single file it opens by itself. In a batch of several files, the ones that need teaching are listed on the left under **Needs mapping** — click **Map fields…** on each.
4. **Answer each step** (details below). BaselineLab pre-fills every step with its best guess, so often you just check it and click **Continue**. The live count at the bottom ("*N* transactions") tells you whether you're on track.
5. **On the Values step, check the signs.** A purchase or bill must read **"money out"** and a deposit or card payment **"money in"**. If they're backwards, turn on **Amounts are flipped**.
6. **On Review, untick anything that isn't a real transaction** — running balances, subtotals, stray text.
7. Leave **Save this mapping** on and click **Review *N* for import…**. You land on the standard import preview, with the usual duplicate checks; click **Import** to finish.

The next statement from that bank imports straight to the preview — the mapper never appears again unless the bank changes its layout.

![The field mapper](manual-images/05b-field-mapper.png)

The mapper is a short wizard — each answer makes the next question easier, and BaselineLab pre-fills every step with its best guess, so most files are just a few clicks of **Continue**:

1. **Separator** — pick what divides the columns (comma, semicolon, tab, pipe); the file re-splits live below as you choose.
2. **Rows** — click the row that holds the column names; anything above it (bank preambles, address blocks) is struck out and ignored.
3. **Fields** — point **Date**, **Description**, and **Amount** (or separate Debit/Credit columns, plus optional Memo and Reference) at columns. Each choice shows the column's real name and two sample values.
4. **Values** — the gotcha step, with your own data as the answer key: the date-order choices each show your first date interpreted that way ("05.08.2026 → 2026-08-05" vs. "2026-05-08"), and the **flipped amounts** and **European decimals (1.234,56)** switches show exactly how your first amount will be read.
5. **Review** — the parsed transactions themselves: dates, descriptions, signed amounts, the net total, and *why* any rows were skipped. Every row has a **checkbox** — untick anything that isn't a real transaction (a running balance or stray text can share a row shape with the real thing), and the count and net update live. Nothing is imported on this screen: the button hands your ticked rows to the standard import preview, with its duplicate check and final confirmation still ahead.

An OFX-style file gets the same treatment with tags instead of columns (pick the tag that starts each transaction, then link tags to fields).

**A PDF statement gets its own wizard, on the actual page.** BaselineLab renders the statement full-size and opens on the page that looks most like a transaction table:

1. **Page** — flip to the page with your transactions (usually pre-selected).
2. **Rows** — drag a box around the transaction rows. The box applies to *every* page, so a table that continues across pages is captured automatically — draw it tall.
3. **Date / Description / Amount** — one step each: drag a vertical stripe over that column. Skip any running-balance column next to the amounts (a currency column like "USD" is fine — it's ignored).
4. **Values and Review** work as above.

Every box and stripe is adjustable after you draw it: **drag a round handle** to move just that edge, **grab the middle** to move the whole thing, or **drag anywhere outside it** to redraw from scratch.

Leave **"Save this mapping"** on and BaselineLab remembers the format: the next file with the same shape imports automatically, with a "Used saved mapping" note in the preview. If a bank later renames its columns, the mapper simply reopens (mappings follow column *names*, so mere reordering adapts silently). Saved mappings are listed — and can be deleted — in **Settings → Saved import mappings**.

A few PDFs can't be mapped: scanned documents with no text layer, and statements that print no year anywhere. The live preview makes that obvious immediately — for those, use the bank's CSV/QFX export instead.

---

## 6. Recurring series — teaching the app your rhythm

Open **Recurring** in the toolbar, then click **Run detection** (detection also runs after every import). Anything that repeats on a steady cadence — weekly, biweekly, monthly, quarterly, or annual — becomes a **series**.

![Recurring list](manual-images/06-recurring.png)

Each series has a colored dot, and the color determines whether it's projected in your forecast:

| Dot | Meaning | Projected? |
|---|---|---|
| 🟡 **Yellow** | Detected, awaiting your confirmation | Only if you flip the Forecast's "Include yellow series" toggle |
| 🟢 **Green** | Confirmed by you (or seen often enough to auto-promote) | **Yes** |
| ⚪ **Gray** | Dismissed by you | Never |

**This review is the highest-leverage ten minutes in the app.** Go down the list:

- Real bills and subscriptions → **Confirm**.
- **Your income too!** Paychecks, Social Security, pension, regular brokerage deposits — confirm them. *Income only enters the forecast through confirmed series and planned future events.* If your paycheck sits unconfirmed at yellow, the forecast sees no income and everything looks dire.
- Coincidences and one-offs → **Dismiss** (recoverable later via **Restore**).

Each row shows the account, cadence, occurrence count, last-seen and next-due dates, and the **projected amount** — computed from history (average of monthly averages with a year of data; median of the last six otherwise; outliers trimmed). The **⋯ menu → "Edit override amount…"** lets you pin a fixed amount instead — useful when you know a bill is changing, or to set a brokerage draw to what you actually take monthly.

A series that stops appearing in your imports eventually gets an orange **Stale** badge and quietly stops projecting — dead subscriptions don't haunt your forecast forever.

---

## 7. Future events — things you know are coming

Recurring detection only knows the past. For everything you *know* is coming that history can't show — a trip's final payment, an annual insurance premium, an expected bonus, a planned brokerage withdrawal — open **Future Events** and click **Add Future Event**.

![Future events](manual-images/07-future-events.png)

- **Amount is signed**: positive = income, negative = expense.
- **Account**: assign the event to the account (or card) it will hit, or leave it **Unassigned** to affect only the total-cash line.
- **Recurrence**: events can repeat (weekly through annually) with an end date or a count — handy for "$3,000 from the brokerage on the 20th of each month for the next 6 months."

Events show as *Upcoming*, then either become **Reconciled** automatically when a matching transaction is imported, or *Overdue* if the date passes with no match — your cue that the expected thing didn't happen.

**Planned income belongs here.** If you cover gaps with irregular brokerage withdrawals, entering them as dated future events is how the forecast learns the cavalry is coming.

---

## 8. The Inbox — reviewing the app's guesses

The **Inbox** collects everything the engine found but wasn't sure enough to act on alone:

![Inbox](manual-images/08-inbox.png)

- **Transfer-link candidates** — pairs of transactions in different accounts with matching dates (±3 days) and amounts (within 1%) that *look* like the same money moving. **Link** connects them (they'll net to zero in total cash instead of counting twice); **Dismiss** hides the suggestion for this session.
- **Possible duplicate subscriptions** — the same payee recurring twice at the same cadence (two Netflix charges on different cards, or a $15 → $23 plan change). If both are real, click **Both intentional** and the pair never resurfaces; if one is outdated, dismiss that series in the Recurring list.

You can also link transfers manually: right-click any transaction → **Link to transfer…** and pick its counterpart.

Why linking matters: a card payment is one $500, not two. Linked pairs are excluded from spending averages and net out in totals — unlinked, they'd double-count.

---

## 9. How the forecast thinks

Everything above feeds one engine. For every account, for every day of the horizon, it applies — in order:

1. **Recurring series** (green, plus yellow if toggled) on their cadence.
2. **Everyday spending** — the *discretionary baseline*: for each account, the average month of spending that *isn't* recurring, a transfer, or a planned event, computed from your last six full months with the highest one or two months dropped (so a vacation doesn't get baked in as "normal"). Applied as a smooth daily amount. Outflows only, deliberately — a lucky one-off deposit never inflates projected income.
3. **Future events** on their dates.
4. **Transfer rules**, then **card payment rules** (section 10).
5. **The cash pool** (section 10) — money moves to where it's needed.

Because the baseline recomputes from a rolling window on every refresh, the forecast **self-corrects**: an unusually expensive spring fades out of the numbers over the following months, no cleanup required.

---

## 10. The mappings — wiring money the way you actually run it

This is the heart of BaselineLab. Three kinds of rules, all edited in each account's form (**Edit** on the account page), plus one app-wide setting, teach the forecast your plumbing.

### Card payment rules — *"this card gets paid from that account"*

On each credit card's form, under **Payment behavior**:

![Payment behavior](manual-images/09-payment-behavior.png)

- **Pay this card automatically** — turn it on.
- **From account** — the deposit account your autopay pulls from.
- **Pay on day** — the day of month the payment lands (1–28).
- **Statement closes on a known day** — your card's cycle closing day (from any statement). Used by the "Pay statement balance" forecasting mode, below.
- **Strategy** — *Statement balance* (pay what's owed — most people's autopay), *Fixed amount*, or *Minimum (percent)* with a $25 floor.
- **Cap payment by available funds** — leave this **on**. It's what makes shortfalls visible: when the source account can't cover the payment, the forecast pays what it can and *warns you about the gap* instead of pretending.
- **Minimum reserve on source** — optionally keep a floor on the funding account that payments never drain below.

### Payment timing — *"but charges after the closing date aren't due yet"*

**Settings → Forecasting → Card payments** offers two models:

- **Pay full balance on due day** (default) — each projected payment clears everything owed that day. Conservative: cash leaves about one statement cycle early, so warnings run early rather than late.
- **Pay statement balance** — payments cover only the balance as of each card's closing day; later charges roll to the next cycle, exactly like real autopay. The card carries its realistic floating balance. Requires the closing day to be set per card (cards without one keep the conservative behavior).

### Transfer rules — *"I move money from here to there on schedule"*

On each deposit account's form, under **Transfer behavior**:

![Transfer behavior](manual-images/10-transfer-behavior.png)

- **Transfer from this account automatically**, a **To account**, and a **day of month**.
- Strategy **"Everything above a floor"** (a *sweep* — moves whatever sits above the floor; self-adjusting as income drifts; the right choice for "my income lands in checking, I move it to savings") or **"Fixed amount"**.

Transfers fire *before* card payments on the same day, so a sweep into your payment account funds that day's autopay.

### The cash pool and thresholds — *"money goes wherever it's needed"*

Real households don't let one account starve while another has plenty — when an account runs low, you top it up from wherever the money is. The forecast models exactly that. With **Cash pool** on (it's on by default, toggleable in the Forecast view):

- Every deposit account has a floor — its **shortfall threshold**.
- When an account is about to drop below its floor (a bill hits, or a card payment comes due against it), the pool tops it up from other accounts' surplus, largest surplus first. These moves appear in the forecast as *pool transfers*.
- **When the whole pool can't cover a need, that's a real shortfall** — a dated, quantified *"you will need $X more by DATE"* signal.

**Give each account an honest threshold** (the "keep at least this much here" number). You can set it in the account form, or live in the Forecast view: select an account in the View picker and the Threshold field edits that account's floor directly.

### A worked example

Income lands in **Checking** on the 3rd and 17th. Four cards autopay from **Savings** on the 8th and 28th. You keep about $2,000 in checking and sweep the rest:

1. Each card: *Payment behavior* → paid automatically, from **Savings**, statement balance, cap on, closing day set.
2. Checking: *Transfer behavior* → transfer automatically to **Savings**, day 20, "Everything above a floor," keep **$2,000**.
3. Checking threshold $500, Savings threshold $1,000 — the pool holds both there if it can.
4. Settings → Forecasting → **Pay statement balance**.

Now the forecast mirrors your real life: income pools into savings, cards get paid on real timing, accounts hold their floors — and the moment the *whole system* can't cover something, you get a date and a dollar amount.

---

## 11. The Forecast

Select **Forecast** in the sidebar.

![Forecast — total cash](manual-images/11-forecast-total.png)

**Controls, left to right:**

- **View** — Total cash, All accounts overlay, or any single account.
- **Horizon** — 30 days to 5 years.
- **Threshold** — with a single account selected, this shows **and edits** that account's shortfall threshold (saved to the account, drives the pool). On Total cash / overlay it's just a reference line.
- **Include yellow series** — project unconfirmed recurring series too.
- **Discretionary baseline** — include everyday spending (on by default; the footer shows each account's computed monthly rate so you can sanity-check it).
- **Cash pool** — the money-moves-where-needed behavior (on by default; turn it off to see each account fend for itself).

**Reading the chart:**

- **Hover** anywhere for a dashed day-line and a floating readout with the date and exact balance — on the all-accounts overlay it lists every account's balance for that day.
- **Click a day** to pin the **contributors panel**: every projected item landing that day — bills, income, card payments in/out, pool transfers, ongoing-spend totals — each with a colored badge. This answers "why does the line move here?"
- With a single account selected and no day pinned, the panel lists all of that account's upcoming contributors chronologically.

![Forecast — single card with contributors](manual-images/12-forecast-account.png)

**The risk banner** across the top counts the projected shortfalls in the horizon and lists the first few. Two kinds appear:

- **Card-payment shortfall** — on a payment day, even after pooling every available dollar, the payment couldn't be made in full. The amount is the gap.
- **Pool shortfall** — an account needed a top-up and the whole pool was short. The label reads like the action item it is: *"need $X more by DATE (total $Y)"*, at most one per account per month.

**These entries are the point of the app.** Read them as your funding to-do list: *arrange $X of new money — a brokerage draw, whatever your source is — before this date.* **Jump to first** takes the chart there. When the banner is green ("No shortfalls projected"), your plan covers the horizon.

**"How much do I need for the next month?"** — Set **Horizon** to 30 days and read the banner. Green means the next month is fully funded, including every projected card payment; otherwise the entries *are* the answer — each one a dollar amount and a deadline, and their sum is what the month needs. Widen the horizon step by step to see when the next need lands.

**The banner always judges your whole plan.** No matter which account the View picker is showing — even while you're staring at one card's scariest chart — the shortfall count and its entries cover *every* account, card payment, transfer, and pool move together. A green banner means the **entire household** is funded for the horizon, full stop. So a single account's line can look alarming while the banner stays green: that's the system telling you the money exists and will be where it needs to be. One glance, one verdict, any screen.

Numbers under the chart show what fed the forecast: accounts, transactions, how many series projected, pending events, rules, and the per-account everyday-spend rates.

---

## 12. The Money Map

Select **Money Map** in the sidebar — the whole system on one screen:

![Money Map](manual-images/13-money-map.png)

Four columns, connected by flowing bands whose **thickness is proportional to monthly dollars**:

| Column | Contains |
|---|---|
| **Income sources** | Everyone who regularly pays you |
| **Deposit accounts** | Checking and savings, each showing its net monthly flow |
| **Credit cards** | Each card, showing its monthly burn |
| **Spending** | Your top payees per account, plus one "Everyday & other" box for everything smaller and day-to-day spending |

Colors: **green** = income · **red** = spending · **blue** = card payments · **straw yellow** = transfers/sweeps.

- **Hover any box** (Mac) or **tap it** (iPad and iPhone) to isolate it — unrelated flows fade, and a readout lists every flow touching that box with exact monthly amounts and rule details ("Autopay day 8 · statement closes day 20 · ≈ $663/mo"). The **≈** marks estimates — sweeps and statement-balance autopays don't have a fixed amount, so the map shows what they average. On iPhone the map keeps its full width and pans sideways — or turn the phone to landscape to see more of it at once.

![Money Map — hovering a savings account isolates its flows](manual-images/14-money-map-hover.png)
- The **bottom bar** is the punchline: **Coming in** vs **Going out** per month, and the **Net**. Regular activity only — one-off events and unplanned deposits aren't in these totals.

All numbers are monthly equivalents of your *confirmed* recurring activity plus everyday-spend averages — the same math as the forecast, drawn as a picture.

---

## 13. Keeping your data safe

- **iCloud sync** — automatic when signed in; your private database, no third parties.
- **Automatic local backups** — once a day at launch, the app writes a full export (per-account CSVs + a complete JSON snapshot) into its own storage, keeping the last seven. Silent and automatic.
- **Manual export** — **Settings → Backup → Export everything…** writes that same timestamped folder anywhere you choose (an external drive is a fine idea). This is your portable, iCloud-independent backup.
- **Undo an import** — Settings → Import history → **Undo** removes exactly that import's rows and clears any transfer links pointing at them (section 5, "Fixing an import that went wrong").
- **Danger zone** — deletes all *imported* data while keeping accounts and anchors, for starting history over.
- **Version guard** — if you ever launch an outdated copy of BaselineLab against a database a newer version has upgraded, the old copy refuses to open it (with a clear message) rather than risk damaging it. Keep one copy of the app installed, and always run the newest.

---

## 14. Troubleshooting

**"Everything slides to zero!"** — Almost always missing income. Open Recurring and confirm your paycheck/deposit series (yellow doesn't project). If you fund gaps with irregular withdrawals, add them as Future Events or set an override on the deposit series.

**"An account slides even though the household has money."** — The Cash pool toggle is off, or the account's threshold is unset. With pooling on and honest thresholds, accounts hold their floors and only *real* household-level gaps get flagged.

**"The forecast says I'm overspending."** — It might be right; that's the job. Check the per-account *Ongoing spend* rates in the Forecast footer against your instincts. The window is your last six months (highest 1–2 dropped) and self-corrects as unusual months age out. The shortfall entries tell you exactly how much to arrange, by when, in the meantime.

**"I imported a statement into the wrong account."** — Settings → Import history → **Undo** on that entry, then import the file again into the right account. Step by step in section 5, "Fixing an import that went wrong."

**"A bill/subscription shows twice."** — Check the Inbox for a duplicate-subscription flag; dismiss the outdated series in Recurring. For rows imported twice via different formats, run **Settings → Find cross-format duplicates…**. It flags rows in the same account with the same date and amount that came from *different* statement files (two matching charges on a single statement are real and are left alone), plus any exact copies of one transaction. Nothing is deleted until you review the list and confirm — glance down it before you do.

**"A transfer or card payment counts as spending."** — The two sides aren't linked. Check the Inbox for the candidate pair, or right-click the transaction → **Link to transfer…**. **Settings → Audit existing transfer links…** reviews links already made, including links whose other half was deleted — unlink those so the transaction can pair again.

**"My card's projected payment is bigger than my statement."** — You're in the default "pay full balance" mode, which pays everything owed on the due day. Switch Settings → Forecasting to **Pay statement balance** and set each card's closing day for real-world timing.

**"My bank's file won't import."** — If the file opens the field mapper, map the date/description/amount fields once (see "When a file needs help") — BaselineLab remembers the format from then on. If a *previously working* format suddenly opens the mapper, your bank changed its column names; map it once more and the new shape is saved.

**"It says this copy of BaselineLab is out of date."** — You launched an older copy of the app than the one that last touched your data. Find and launch the newest copy; delete stale ones.

---

## 15. Glossary

| Term | Meaning |
|---|---|
| **Anchor balance** | The known-true balance (and date) each account's projection is built from |
| **Recurring series** | A detected repeating transaction pattern; 🟡 unconfirmed / 🟢 confirmed / ⚪ dismissed |
| **Discretionary baseline** | An account's average month of non-recurring spending ("Ongoing spend"), applied daily |
| **Future event** | A dated income or expense you plan manually; reconciles automatically when it arrives |
| **Transfer link** | Two transactions marked as the same money moving between accounts |
| **Card payment rule** | The autopay mapping: which account pays a card, when, and how much |
| **Statement closing day** | The day a card's cycle closes; enables realistic payment timing |
| **Transfer rule** | A scheduled move between deposit accounts — a fixed amount or a sweep-above-floor |
| **Shortfall threshold** | An account's floor: flag level and cash-pool top-up target |
| **Cash pool** | Forecast behavior where deposit accounts cover each other's needs before anything is called short |
| **Shortfall** | A dated, quantified projected gap the whole plan can't cover — your signal to arrange money |
| **Horizon** | How far ahead the forecast runs (30 days–5 years) |
| **Reconciled** | A future event matched to a real imported transaction |
| **Stale** | A series that stopped occurring and is no longer projected |
| **FITID** | The bank's unique transaction ID; the strongest duplicate protection |

---

*BaselineLab keeps your history honest, your projections skeptical, and your warnings early. The rest is up to you.*
