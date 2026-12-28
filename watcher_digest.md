# Incentive Watcher — review needed — 2026-12-28

**Coverage: 57 of 61 targets live, 4 blind.** A blind target reports nothing, which looks exactly like good news.

```
INCENTIVE CANON WATCHER — 2026-12-28
Targets: 61 | staged to pending[]: 0

LIVE VALUES (semantics=value):
  MO detected=$7,860,522  https://mofilm.org/tax-incentives/motion-media-production/

BLOCKED (403 — needs a fallback source):
  AZ az_cc  https://www.azcommerce.com/film-media/incentive/
  MN mn_emn  https://www.exploreminnesota.com/film/incentives

FETCH ERRORS:
  MS ms_code — HTTP 404
  PR pr_ddec — Exception: Address unavailable: https://puertoricofilm.ddec.pr.gov/incentives/

STALENESS (verified_on age — silence is not confirmation):
  [WARN] AL Alabama — 131 days since verified
  [WARN] AZ Arizona — 131 days since verified
  [WARN] AR Arkansas — 131 days since verified
  [WARN] CO Colorado — 131 days since verified
  [WARN] CT Connecticut — 131 days since verified
  [WARN] DE Delaware — 131 days since verified
  [WARN] DC Dist. of Columbia — 131 days since verified
  [WARN] GA Georgia — 131 days since verified
  [WARN] HI Hawaii — 131 days since verified
  [WARN] IL Illinois — 131 days since verified
  [WARN] IN Indiana — 131 days since verified
  [WARN] KY Kentucky — 131 days since verified
  [WARN] LA Louisiana — 131 days since verified
  [WARN] ME Maine — 131 days since verified
  [WARN] MD Maryland — 131 days since verified
  [WARN] MA Massachusetts — 131 days since verified
  [WARN] MN Minnesota — 131 days since verified
  [WARN] MS Mississippi — 131 days since verified
  [WARN] MO Missouri — 131 days since verified
  [WARN] MT Montana — 131 days since verified
  [WARN] NE Nebraska — 131 days since verified
  [WARN] NV Nevada — 131 days since verified
  [WARN] NM New Mexico — 131 days since verified
  [WARN] NC North Carolina — 131 days since verified
  [WARN] OH Ohio — 131 days since verified
  [WARN] OK Oklahoma — 131 days since verified
  [WARN] OR Oregon — 131 days since verified
  [WARN] PA Pennsylvania — 131 days since verified
  [WARN] PR Puerto Rico — 131 days since verified
  [WARN] RI Rhode Island — 131 days since verified
  [WARN] SC South Carolina — 131 days since verified
  [WARN] TX Texas — 131 days since verified
  [WARN] UT Utah — 131 days since verified
  [WARN] WA Washington — 131 days since verified
  [WARN] WV West Virginia — 131 days since verified
  [WARN] WI Wisconsin — 131 days since verified
  [WARN] TN Tennessee — 109 days since verified
  [WARN] VA Virginia — 109 days since verified

Source-ranking exceptions in play: statute/reg > revenue > film office > industry.
  RI: statute governs; the administrative regulations are stale despite being binding.
  WA: washingtonfilmworks.org (a 501(c)(6) nonprofit) is the authoritative administrator, not a state agency.
  TN: the film-office page contradicts itself on the same page — never auto-resolve; human review required.

Nothing here changed a canon value. CHANGED/VALUE/TRAP rows are staged in pending[] for approval in the app.
```
