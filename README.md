<p align="center">
  <img src="assets/logo.svg" alt="RCNewsFeeder — by Javad Razavi (The Solution Maker)" width="740">
</p>

<p align="center">
  <em>A tiny MetaTrader&nbsp;5 service that feeds FundedNext-aligned economic-calendar news to <a href="https://github.com/Sjrazaviebra/RiskCockpit">RiskCockpit</a>.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-MetaTrader%205-C79A3A" alt="MetaTrader 5">
  <img src="https://img.shields.io/badge/type-service-1C1917" alt="Service">
  <img src="https://img.shields.io/badge/trading-read--only-3F6212" alt="Read-only">
  <img src="https://img.shields.io/badge/license-source--available-7A5210" alt="Source-available">
</p>

---

## Why this exists

MetaTrader&nbsp;5 **forbids `WebRequest()` inside indicators** (it returns `-1` / error `4014`, even when the URL is whitelisted — the call is only allowed from Experts, scripts and **services**).

RiskCockpit is an **indicator**, so it cannot fetch anything from the web on its own. `RCNewsFeeder` is the missing half: a minimal **service** (services *are* allowed to `WebRequest`) that downloads the calendar and drops the exact file RiskCockpit reads.

## What it does

- Fetches the public **ForexFactory (FairEconomy)** weekly economic calendar once an hour.
- Writes the raw response to `MQL5\Files\ff_calendar_thisweek.json` (terminal-local, binary).
- RiskCockpit reads that file and its news row flips from **`[MT]`** (MetaTrader's own calendar) to **`[FF]`** — the FundedNext-aligned classification.

```
   RCNewsFeeder  ──WebRequest✓──▶  nfs.faireconomy.media  (ForexFactory weekly)
        │
        └── writes ──▶  MQL5\Files\ff_calendar_thisweek.json  ──read──▶  RiskCockpit  →  [FF]
                                                                              ▲
                                        ( an indicator can't WebRequest ──────┘ )
```

## Do I actually need it?

**No — RiskCockpit works out of the box** using MetaTrader's built-in calendar (`[MT]` mode). `RCNewsFeeder` is an **optional upgrade**: it makes the news classification match FundedNext exactly (MetaTrader under-rates some events FundedNext restricts, e.g. central-bank speeches). It is free, **read-only**, and never touches your trading.

## Install (~2 minutes)

1. **Compile** — open `RCNewsFeeder.mq5` in MetaEditor and press **F7** (0 errors, 0 warnings). *(Or drop a pre-built `.ex5` into `MQL5\Services\`.)*
2. **Whitelist the URL** — in MetaTrader&nbsp;5: **Tools → Options → Expert Advisors**, tick **"Allow WebRequest for listed URL"** and add:
   ```
   https://nfs.faireconomy.media
   ```
3. **Start it** — in the **Navigator → Services**, right-click **RCNewsFeeder → Add service**, then **Start**.
4. **Verify** — in the **Experts** log you should see:
   ```
   RCNewsFeeder: wrote 13344 bytes (HTTP 200).
   ```
   *(If you see `err=4014`, the whitelist step didn't take — redo step&nbsp;2.)*
5. **Refresh RiskCockpit** — change the chart timeframe once. The news badge switches to **`[FF]`**.

## Configuration

| Input | Default | Meaning |
|-------|---------|---------|
| `InpRefreshMinutes` | `60` | How often to refresh the calendar file (minutes). |

## Safety

- **Read-only**: it writes exactly **one** file and never opens, modifies or closes any trade.
- Writes with `FILE_SHARE_READ | FILE_SHARE_WRITE` so RiskCockpit can read during the hourly refresh — no collision.
- **Stale-guard**: RiskCockpit ignores the file if it is older than 8 days, so a stopped service simply falls back to `[MT]`, never to stale data.

## License

Source-available — see [`LICENSE`](LICENSE). View & evaluate freely; no reuse, redistribution or resale without written permission.

---

<p align="center">
  <strong>Javad Razavi</strong> — <em>The Solution Maker</em><br>
  <a href="https://javadrazavi.fr">javadrazavi.fr</a>
</p>
