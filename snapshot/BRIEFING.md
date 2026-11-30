# Empire Daily Briefing — 2026-11-30
_Generated 2026-11-30 08:00:05 _

## 1. Market State

- **VIX** 23.50 (-1.30% vs prev close)
- **S&P 500** ~7,317 (SPY $731.73, +0.47%)
- **Oil (USO)** $139.44 (+1.21%)
- **BTC (IBIT)** $33.66 (-0.59%)
- **Regime**: MODERATE
  > MODERATE (owner ruling 2026-11-06, EFFECTIVE 2026-11-05, recorded 2026-11-06): the ruled `to_moderate` trigger breached on the 2026-11-05 close, VIX 28.18 > 27 — the only close above 27 in 65 recorded sessions, reached from a 16.61 close the session before. 5-day avg 21.24, 14-day 19.08, 16 of 65 closes above 17, 3 above 20. Posture knobs UNCHANGED and NO-RETRO: 65/85 edge floors, 7-day earnings blackout, semi block, csp_vix_minimum 14, 50% target / 2.0x stop / 0.70 roll / 1-DTE time stop all hold. The C2 CSP floor is NOT binding in this band (VIX 28.18, 14.18 points clear) — cohort quality, not volatility, is still the constraint. NOTHING HAS OPENED SINCE 2026-10-29: the kill switch has been tripped since 2026-11-03 and the reset is Peter's typed action. READ THE BREACH WITH ITS CAVEATS: it is single-armed, and 'sustained' with no day count is a single-close check — under a 2-day reading it is not breached. SEPARATELY: the six trigger questions are DEFERRED to a trigger-table v2 spec after the deploy reference (owner ruling 2026-11-06 evening, item C). The label is NARRATIVE ONLY — csp_enabled and csp_vix_minimum are the only regime knobs that gate, both unchanged — so an odd direction word is a wrong sentence, not a wrong trade. The watcher's private band table is GONE: its ladder now derives from this file's own regime_change_triggers (#85, closed).
- **Sector leaders**: Discr +0.95%, Tech +0.95%, Energy +0.86%
- **Sector laggards**: Staples -0.30%, Financials -0.19%, Health -0.16%
- **Triggers armed**:
  - ⚠ VIX 23.5 ≥ 20 (would arm LOW-ELEVATED)

## 2. Open Positions

**0 open** — 🔴0 🟠0 🟡0 🟢0

_No open positions._

## 3. Events This Week

- **Fri 12/04** — OPEX: Weekly Options Expiration
- **Wed 12/09** — FOMC: FOMC Rate Decision (Dec 8-9)
- **Fri 12/11** — OPEX: Weekly Options Expiration
- Tue 12/01 — MRVL earnings — MRVL Earnings Report
- Tue 12/01 — CRWD earnings — CRWD Earnings Report
- Wed 12/02 — CRM earnings — CRM Earnings Report
- Wed 12/02 — SNOW earnings — SNOW Earnings Report
- Wed 12/02 — AI earnings — AI Earnings Report
- Mon 12/07 — RR earnings — RR Earnings Report
- ✓ No earnings inside current option windows

## 4. Paper Trading Activity

- **Open**: 13 single-leg + 10 spreads
- **Yesterday**: +0 opens, 0 closes ($0.00 realized)
- **Total closed**: 316 (71% win rate, $2,330.00 total PnL)
- **Real-eligible vs paper-only**: 193 real / 136 paper
  - real_eligible: 193 opened, 181 closed, win_rate=66%, avg=$-15
  - paper_only: 136 opened, 135 closed, win_rate=78%, avg=$37

## 5. Action Items

✓ All positions stable, no action required.

## 6. System Health

- ⚠ Token: 6d old, 1d remaining (source: refresh_token_issued) — warn
- ✓ Dashboard: 256ms
- ✓ Launchd jobs loaded: 30 com.empire.*
- Positions sync: 1-25 16:00:05,049 [empire.positions_sync] INFO: === SYNC COMPLETE: 0 closed, 0 inserted, drift 0 ===
- ⚠ Recent errors in: dashboard.err
