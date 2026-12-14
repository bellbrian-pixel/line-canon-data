# Incentive Watcher — review needed — 2026-12-14

**Coverage: 43 of 47 targets live, 4 blind.** A blind target reports nothing, which looks exactly like good news.

```
INCENTIVE CANON WATCHER — 2026-12-14
Targets: 47 | staged to pending[]: 0

LIVE VALUES (semantics=value):
  MO detected=$7,860,522  https://mofilm.org/tax-incentives/motion-media-production/

BLOCKED (403 — needs a fallback source):
  AZ az_cc  https://www.azcommerce.com/film-media/incentive/
  MN mn_emn  https://www.exploreminnesota.com/film/incentives

FETCH ERRORS:
  MS ms_code — HTTP 404
  PR pr_ddec — Exception: Address unavailable: https://puertoricofilm.ddec.pr.gov/incentives/

STALENESS (verified_on age — silence is not confirmation):
  [WARN] AL Alabama — 117 days since verified
  [WARN] AZ Arizona — 117 days since verified
  [WARN] AR Arkansas — 117 days since verified
  [WARN] CA California — 117 days since verified
  [WARN] CO Colorado — 117 days since verified
  [WARN] CT Connecticut — 117 days since verified
  [WARN] DE Delaware — 117 days since verified
  [WARN] DC Dist. of Columbia — 117 days since verified
  [WARN] GA Georgia — 117 days since verified
  [WARN] HI Hawaii — 117 days since verified
  [WARN] IL Illinois — 117 days since verified
  [WARN] IN Indiana — 117 days since verified
  [WARN] IA Iowa — 117 days since verified
  [WARN] KY Kentucky — 117 days since verified
  [WARN] LA Louisiana — 117 days since verified
  [WARN] ME Maine — 117 days since verified
  [WARN] MD Maryland — 117 days since verified
  [WARN] MA Massachusetts — 117 days since verified
  [WARN] MN Minnesota — 117 days since verified
  [WARN] MS Mississippi — 117 days since verified
  [WARN] MO Missouri — 117 days since verified
  [WARN] MT Montana — 117 days since verified
  [WARN] NE Nebraska — 117 days since verified
  [WARN] NV Nevada — 117 days since verified
  [WARN] NJ New Jersey — 117 days since verified
  [WARN] NM New Mexico — 117 days since verified
  [WARN] NY New York — 117 days since verified
  [WARN] NC North Carolina — 117 days since verified
  [WARN] OH Ohio — 117 days since verified
  [WARN] OK Oklahoma — 117 days since verified
  [WARN] OR Oregon — 117 days since verified
  [WARN] PA Pennsylvania — 117 days since verified
  [WARN] PR Puerto Rico — 117 days since verified
  [WARN] RI Rhode Island — 117 days since verified
  [WARN] SC South Carolina — 117 days since verified
  [WARN] TX Texas — 117 days since verified
  [WARN] UT Utah — 117 days since verified
  [WARN] WA Washington — 117 days since verified
  [WARN] WV West Virginia — 117 days since verified
  [WARN] WI Wisconsin — 117 days since verified
  [WARN] TN Tennessee — 95 days since verified
  [WARN] VA Virginia — 95 days since verified

Source-ranking exceptions in play: statute/reg > revenue > film office > industry.
  RI: statute governs; the administrative regulations are stale despite being binding.
  WA: washingtonfilmworks.org (a 501(c)(6) nonprofit) is the authoritative administrator, not a state agency.
  TN: the film-office page contradicts itself on the same page — never auto-resolve; human review required.

Nothing here changed a canon value. CHANGED/VALUE/TRAP rows are staged in pending[] for approval in the app.
```
