# GMmoney (Global Minipil Money) — Task Plan

## 1. Rebrand
- [x] Rename GFairmony → GMmoney everywhere (HTML, JS, CSS, README, CSV exports, emails)
- [x] Rename namespace GFM → GMM (storage keys, wallet IDs, events, API keys, URLs)
- [x] New GMmoney "G" monogram logo
- [x] Add "Global Minipil Money" tagline to cover hero

## 2. Instant, no-approval settlement
- [x] Rebuild network.js with three lanes: Ghost (lagos-1), Vacuum (abuja-1), Wave (frankfurt-1)
- [x] Auto-route to fastest healthy lane; automatic failover to next lane on drop
- [x] Force status success — no pending, no approval queue, no manual review
- [x] Instant transport floor (14–40ms) instead of 140–400ms
- [x] Record lane + settlement on every ledger row
- [x] Remove auto-approve toggle; replace with locked "Always on" instant settlement
- [x] Remove seeded "pending" transaction so nothing reads as an approval queue

## 3. Admin network UI
- [x] Settlement lanes board (latency, health, traffic, active lane badge)
- [x] Routing mode: Fastest / Ghost / Vacuum / Wave
- [x] Lane column in request log; lane + settlement + approval in response preview
- [x] Instant settlement strip on network page
- [x] Network status card on customer dashboard shows fastest lane + latency

## 4. Cover page
- [x] Rewrite network section: "Three lanes. One instant credit."
- [x] Lane chips with region + latency
- [x] Update hero copy, stats, floating cards

## 5. Verify & Deliver
- [x] Verify credit end-to-end: success status, lane recorded, ~16–31ms, approval not_required
- [x] Verify failover (Ghost off → Vacuum settles), pinning, and no-route 503
- [x] Verify suspended-account rejection still works
- [x] Rebuild gmmoney-web/ + gmmoney-web.zip
- [x] Rewrite README for GMmoney + lanes
- [x] Deploy and verify cover, dashboard, admin login, network page, live credit
