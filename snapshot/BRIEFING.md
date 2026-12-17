# Empire Daily Briefing — 2026-12-17
_Generated 2026-12-17 08:00:01 _

## 1. Market State

- **VIX** 21.94 (-7.70% vs prev close)
- **S&P 500** ~7,049 (SPY $704.92, +1.26%)
- **Oil (USO)** $135.33 (+2.26%)
- **BTC (IBIT)** $25.76 (+4.04%)
- **Regime**: MODERATE
  > MODERATE (owner ruling 2026-11-06, EFFECTIVE 2026-11-05, recorded 2026-11-06): the ruled `to_moderate` trigger breached on the 2026-11-05 close, VIX 28.18 > 27 — the only close above 27 in 65 recorded sessions, reached from a 16.61 close the session before. 5-day avg 21.24, 14-day 19.08, 16 of 65 closes above 17, 3 above 20. Posture knobs UNCHANGED and NO-RETRO: 65/85 edge floors, 7-day earnings blackout, semi block, csp_vix_minimum 14, 50% target / 2.0x stop / 0.70 roll / 1-DTE time stop all hold. The C2 CSP floor is NOT binding in this band (VIX 28.18, 14.18 points clear) — cohort quality, not volatility, is still the constraint. NOTHING HAS OPENED SINCE 2026-10-29: the kill switch has been tripped since 2026-11-03 and the reset is Peter's typed action. READ THE BREACH WITH ITS CAVEATS: it is single-armed, and 'sustained' with no day count is a single-close check — under a 2-day reading it is not breached. SEPARATELY: the six trigger questions are DEFERRED to a trigger-table v2 spec after the deploy reference (owner ruling 2026-11-06 evening, item C). The label is NARRATIVE ONLY — csp_enabled and csp_vix_minimum are the only regime knobs that gate, both unchanged — so an odd direction word is a wrong sentence, not a wrong trade. The watcher's private band table is GONE: its ladder now derives from this file's own regime_change_triggers (#85, closed).
- **Sector leaders**: Tech +2.57%, Energy +1.18%, Indust +0.79%
- **Sector laggards**: Staples -0.67%, REIT -0.02%, Utilities +0.02%
- **Triggers armed**:
  - ⚠ VIX 21.9 ≥ 20 (would arm LOW-ELEVATED)
  - ⚠ Oil ETF +2.3% today, watch $105 trigger

## 2. Open Positions

**0 open** — 🔴0 🟠0 🟡0 🟢0

_No open positions._

## 3. Events This Week

- **Fri 12/18** — Monthly opex Friday
- **Fri 12/18** — OPEX: Monthly Options Expiration (Dec 2026)
- **Fri 12/25** — OPEX: Weekly Options Expiration
- Thu 12/17 — NKE earnings — NKE Earnings Report
- Thu 12/17 — MU earnings — MU Earnings Report
- Thu 12/17 — RR earnings — RR Earnings Report
- Wed 12/23 — MU earnings — MU Earnings Report
- ✓ No earnings inside current option windows

## 4. Paper Trading Activity

- **Open**: 15 single-leg + 10 spreads
- **Yesterday**: +1 opens, 1 closes ($-51.00 realized)
- **Total closed**: 355 (68% win rate, $1,208.00 total PnL)
- **Real-eligible vs paper-only**: 231 real / 139 paper
  - real_eligible: 231 opened, 217 closed, win_rate=63%, avg=$-17
  - paper_only: 139 opened, 138 closed, win_rate=77%, avg=$35

## 5. Action Items

✓ All positions stable, no action required.

## 6. System Health

- ✓ Token: 3d old, 4d remaining (source: refresh_token_issued) — healthy
- ✓ Dashboard: 292ms
- ✓ Launchd jobs loaded: 30 com.empire.*
- Positions sync: 2-16 16:00:05,676 [empire.positions_sync] INFO: === SYNC COMPLETE: 0 closed, 0 inserted, drift 0 ===
- ✓ No recent errors in *.err logs
