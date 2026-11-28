# GMmoney — Global Minipil Money

A static rebuild of the **GMmoney** (formerly GFairmony) Android app v7.1.1: a
marketing cover page, a customer wallet dashboard, and an admin console for
crediting and debiting balances — all wired through a self-contained settlement
network with three fast lanes: **Ghost**, **Vacuum** and **Wave**.

No build step, no framework, no backend, no third-party API. Plain HTML + CSS +
vanilla JS that runs straight from `file://` or any static host (Netlify,
Vercel, GitHub Pages, S3, cPanel — anything).

---

## The one rule that matters

**Credits are instant. There is no approval step, ever.**

A credit request is routed to the fastest healthy lane and the receiving wallet
is credited in the same call. No pending state, no review queue, no manual
release, no delay. If a lane drops mid-flight, the next fastest lane takes the
request automatically and the customer still sees a single successful credit.

---

## Files

```
index.html                  Cover page / landing dashboard
app.html                    Customer wallet dashboard
admin.html                  Admin console
assets/css/cover.css        Cover page design system
assets/css/styles.css       Customer app design system
assets/css/admin.css        Admin console design system
assets/js/store.js          Data layer: users, ledger, balances, settings
assets/js/network.js        Settlement network: Ghost / Vacuum / Wave routing
assets/js/app.js            Customer dashboard logic
assets/js/admin.js          Admin console logic
assets/img/logo.svg         Brand mark
```

> In the source workspace the cover page is `cover.html`. In the deploy bundle
> it is renamed `index.html` so it loads as the site root, and the customer
> dashboard becomes `app.html`. All links are already rewritten to match.

---

## Running it

**Locally:** open `index.html` (the cover page) in a browser and click through.

**With a local server** (recommended so `localStorage` is shared cleanly):

```bash
python3 -m http.server 8080
# then open http://localhost:8080/
```

**Deploying:** upload the whole folder to any static host. Keep the folder
structure intact — every page loads from `assets/`.

---

## Login

The admin console is protected by a simple demo gate:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `admin` |

Both fields are pre-filled on the login screen — just press **Sign in**. The
alias `admin@gmmoney.com` also works. The session is held in `sessionStorage`,
so closing the tab signs you out.

> This is a front-end demo gate only. If you deploy this publicly, put real
> authentication in front of `admin.html` (server-side login, HTTP basic auth,
> or your host's password protection) — anyone who can read the JS can read the
> credentials.

---

## Cover page (`index.html`)

The landing dashboard that ties the whole product together:

- Sticky nav: Platform, Network, Numbers, Customer app, Admin, Open console
- Dark hero with headline, dual CTAs and four headline stats
- Tilted phone mockup with floating balance / transaction cards
- Two entry cards: Customer dashboard and Admin console
- Platform feature grid (six cards)
- Network strip showing the three live lanes with latency and the credit endpoints
- Numbers row, closing CTA and footer

---

## Customer dashboard (`app.html`)

Everything the app does, in one page:

- Balance card with hide/show toggle, total credit, total debit, wallet ID
- Quick actions: Transfer, Airtime, Data, Pay Bills, Betting, Savings, Loan, Cards
- Money-in / money-out chart for the last 7 days
- Transaction list with All / Credit / Debit filters
- Pilgrim Savings goal card with progress
- Profile block: tier, KYC status, member since, account status
- Settlement network card showing the live fastest lane and its latency
- Rewards tier progress
- Help & support links, reset demo data

---

## Admin console (`admin.html`)

### Overview
Four KPI cards (total wallet balance, lifetime credited, lifetime debited,
transaction count), a grouped credit-vs-debit bar chart for the last 7 days, a
settlement network mini panel (lane health, instant settlement), the six most
recent transactions, and the top five customers by balance.

### Customers
Searchable, filterable table of wallet holders — name, wallet ID, KYC, contact,
tier, balance, status. Each row has **Credit**, **Debit**, suspend/activate and
delete actions. **Add customer** creates a wallet, optionally with an opening
balance (posted instantly through the network).

### Credit / Debit
The money-movement screen.

1. Pick a customer
2. Choose **Credit** or **Debit**
3. Enter amount, narration and category
4. A live preview shows the customer, current balance, and the exact
   **before → after** balance plus the ledger reference *before* you commit
5. Submit — the request is routed to the fastest lane, the wallet is credited
   immediately, and a ledger row is written with the lane it settled on

Validation blocks zero/negative amounts, debits that would overdraw the wallet,
and any movement on suspended accounts. It never blocks a credit for approval.

### Transactions
The full ledger: reference, date, customer, type, channel, status, amount and
the balance after each entry. Filter by type, status and date range, see running
totals, export to CSV, or delete an entry (which reverses its balance impact).

### Settlement Network
The control room for the three lanes:

- **Settlement lanes board** — live latency, health and traffic for Ghost,
  Vacuum and Wave, with the active lane highlighted
- **Routing mode** — Fastest (auto), or pin all traffic to Ghost, Vacuum or Wave
- **Network settings** — environment, network name, network ID, base URL, auth
  type, keys, timeout, currency, webhook
- **Endpoint mapping** for balance, credit, debit, status, customers, webhook
- **Health check** probes all three lanes and returns their latency
- **Request log** — method, path, lane, HTTP status, latency, timestamp
- **Response preview** — the raw JSON envelope of a credit

### Settings
Business profile shown on receipts, currency, transfer fee, min/max transaction
limits, daily limit per customer, and operational switches. Instant settlement
is shown as permanently on — there is no toggle to turn approval back on.

---

## The settlement network

`assets/js/network.js` is the only place transactions are created. It is a
promise-based transport that mimics a real HTTP API — request ids, latency,
status codes, JSON envelopes — but runs entirely in the browser so the demo
works offline.

### Lanes

| Lane | Region | Typical latency | Role |
|---|---|---|---|
| **Ghost** | `lagos-1` | ~34–54 ms | Primary, fastest |
| **Vacuum** | `abuja-1` | ~52–76 ms | Secondary |
| **Wave** | `frankfurt-1` | ~71–99 ms | Tertiary |

In **Fastest** mode every request goes to the lowest-latency healthy lane. If
that lane drops, the request is retried on the next lane in the same call and
the ledger records the lane that actually settled it.

### Calls

```js
// Credit a wallet — settles instantly, no approval
GMM.net.credit({ userId: 'GMM-1001', amount: 50000, title: 'Wallet funding' })
  .then(res => {
    // res.ok, res.status, res.requestId, res.lane,
    // res.data.reference, res.data.balanceBefore, res.data.balanceAfter,
    // res.data.settlement === 'instant', res.data.approval === 'not_required'
  });

// Debit a wallet
GMM.net.debit({ userId: 'GMM-1001', amount: 12000, title: 'Transfer out' });

// Routing controls
GMM.net.lanes();        // live lane health + latency
GMM.net.route();        // lane a credit would use right now
GMM.net.setMode('auto'); // auto | ghost | vacuum | wave | race
GMM.net.probe();        // re-measure all lanes

// Read-only calls
GMM.net.balance('GMM-1001');
GMM.net.lookup('GMM-1001');
GMM.net.status('REF-XXXXXXXXXXXX');
GMM.net.ping();
```

Every credit returns an envelope shaped like:

```json
{
  "requestId": "req_7cd46e7afc3fceff",
  "method": "POST",
  "path": "/wallets/GMM-1003/credit",
  "status": 201,
  "ok": true,
  "lane": "GHOST",
  "laneName": "Ghost Network",
  "region": "lagos-1",
  "settlement": "instant",
  "approval": "not_required",
  "latency": 16,
  "data": {
    "status": "success",
    "reference": "REF-MX0Y30IFLTXX",
    "walletId": "GMM-1003",
    "balanceBefore": 92450.2,
    "balanceAfter": 107450.2,
    "currency": "NGN",
    "settledAt": "2026-11-28T21:39:38.460Z",
    "settlement": "instant",
    "approval": "not_required",
    "lane": "GHOST",
    "attempts": [{ "lane": "GHOST", "ok": true }]
  }
}
```

Network configuration lives in `localStorage` under `gmmoney.network.v1`.
Defaults ship with the network **enabled**, environment **live**, mode
**fastest**, and instant settlement **on**, so everything works out of the box.
A `gmm:net` event fires on every request, which is how the admin request log and
the customer dashboard card stay in sync.

### Making it a real network later

`GMM.net.request()` is the single choke point. Swap its body for a `fetch()` to
your own server and the rest of the app keeps working unchanged:

```js
request(method, path, body) {
  return fetch(this.url(path), {
    method,
    headers: { Authorization: 'Bearer ' + this.config().apiKey },
    body: body ? JSON.stringify(body) : undefined
  }).then(r => r.json());
}
```

Keep secret keys server-side — never in `assets/js/`. When you wire a real
backend, make sure your credit endpoint applies funds synchronously (no approval
workflow) so the "instant" contract holds end to end.

---

## Data model

Everything lives in `localStorage` under the key `gmmoney.db.v1`:

```js
{
  version: 1,
  createdAt: "...",
  users: [ { id, name, phone, email, tier, kyc, status, balance, createdAt } ],
  transactions: [ { id, reference, userId, type, amount, title, category,
                    status, channel, source, note, date, balanceAfter,
                    lane, settlement } ],
  settings: { businessName, supportEmail, supportPhone, currency,
              minAmount, maxAmount, dailyLimit, feePercent, autoApprove }
}
```

The seed ships 8 customers (`GMM-1001` … `GMM-1008`) and 24 transactions. A
`gmm:change` event fires on every write, so the customer dashboard updates live
if it is open in another tab.

**Reset anytime:** Admin → Settings → Reset demo database, or the reset link on
the customer dashboard.

---

## Design tokens

Pulled from the original APK's `assets/Theme.json`:

| Token | Value |
|---|---|
| Purple (primary) | `#6A35FF` |
| Purple (light) | `#875CFF` |
| Ink | `#202046` |
| Red | `#FE5455` |
| Amber | `#E69500` |

Fonts are system stacks; icons are an inline SVG registry (`GMM.icon(name)`),
so there are no external requests and the site works fully offline.

---

## Notes on the old integration

The previous Central Pilgrim API screen, its config, its nav entries and its
settings row have been removed completely. There is no reference to that
provider anywhere in the codebase, and the storage keys were renamed from
`gfairmony.*` to `gmmoney.*`, so any old browser data is ignored rather than
migrated. The only network in this build is the GMmoney settlement network:
Ghost, Vacuum and Wave.
