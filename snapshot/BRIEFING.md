# Empire Daily Briefing — 2026-12-07
_Generated 2026-12-07 08:00:04 _

## 1. Market State

- **VIX** 22.75 (+4.98% vs prev close)
- **S&P 500** ~7,256 (SPY $725.60, -0.34%)
- **Oil (USO)** $138.29 (-0.21%)
- **BTC (IBIT)** $26.51 (-3.77%)
- **Regime**: MODERATE
  > MODERATE (owner ruling 2026-11-06, EFFECTIVE 2026-11-05, recorded 2026-11-06): the ruled `to_moderate` trigger breached on the 2026-11-05 close, VIX 28.18 > 27 — the only close above 27 in 65 recorded sessions, reached from a 16.61 close the session before. 5-day avg 21.24, 14-day 19.08, 16 of 65 closes above 17, 3 above 20. Posture knobs UNCHANGED and NO-RETRO: 65/85 edge floors, 7-day earnings blackout, semi block, csp_vix_minimum 14, 50% target / 2.0x stop / 0.70 roll / 1-DTE time stop all hold. The C2 CSP floor is NOT binding in this band (VIX 28.18, 14.18 points clear) — cohort quality, not volatility, is still the constraint. NOTHING HAS OPENED SINCE 2026-10-29: the kill switch has been tripped since 2026-11-03 and the reset is Peter's typed action. READ THE BREACH WITH ITS CAVEATS: it is single-armed, and 'sustained' with no day count is a single-close check — under a 2-day reading it is not breached. SEPARATELY: the six trigger questions are DEFERRED to a trigger-table v2 spec after the deploy reference (owner ruling 2026-11-06 evening, item C). The label is NARRATIVE ONLY — csp_enabled and csp_vix_minimum are the only regime knobs that gate, both unchanged — so an odd direction word is a wrong sentence, not a wrong trade. The watcher's private band table is GONE: its ladder now derives from this file's own regime_change_triggers (#85, closed).
- **Sector leaders**: Staples +0.94%, Health +0.86%, Comms +0.73%
- **Sector laggards**: Tech -1.61%, Discr -1.23%, Indust -0.58%
- **Triggers armed**:
  - ⚠ VIX 22.8 ≥ 20 (would arm LOW-ELEVATED)

## 2. Open Positions

**0 open** — 🔴0 🟠0 🟡0 🟢0

_No open positions._

## 3. Events This Week

- **Wed 12/09** — FOMC: FOMC Rate Decision (Dec 8-9)
- **Fri 12/11** — OPEX: Weekly Options Expiration
- **Fri 12/18** — OPEX: Monthly Options Expiration (Dec 2026)
- Mon 12/07 — RR earnings — RR Earnings Report
- Tue 12/08 — UEC earnings — UEC Earnings Report
- Wed 12/09 — AVGO earnings — AVGO Earnings Report
- Wed 12/09 — ADBE earnings — ADBE Earnings Report
- Wed 12/09 — AI earnings — AI Earnings Report
- Thu 12/10 — ORCL earnings — ORCL Earnings Report
- Thu 12/10 — COST earnings — COST Earnings Report
- Thu 12/10 — UEC earnings — UEC Earnings Report
- Mon 12/14 — ORCL earnings — ORCL Earnings Report
- ✓ No earnings inside current option windows

## 4. Paper Trading Activity

- **Open**: 14 single-leg + 10 spreads
- **Yesterday**: +0 opens, 0 closes ($0.00 realized)
- **Total closed**: 336 (71% win rate, $2,793.00 total PnL)
- **Real-eligible vs paper-only**: 213 real / 137 paper
  - real_eligible: 213 opened, 200 closed, win_rate=66%, avg=$-11
  - paper_only: 137 opened, 136 closed, win_rate=78%, avg=$37

## 5. Action Items

✓ All positions stable, no action required.

## 6. System Health

- ⚠ Token: 6d old, 1d remaining (source: refresh_token_issued) — warn
- ✓ Dashboard: 211ms
- ✓ Launchd jobs loaded: 30 com.empire.*
- Positions sync: 2-04 16:00:05,933 [empire.positions_sync] INFO: === SYNC COMPLETE: 0 closed, 0 inserted, drift 0 ===
- ✓ No recent errors in *.err logs
