# MetaSecDev Notes

## App Hosting Plan [2026-12-02]

- **Cloudflare R2** chosen for CTI app data feeds instead of AWS or Network Solutions.
- AWS egress is $0.09/GB after 100 GB free; 1 TB/month ≈ $83, 10 TB ≈ $912.
- Network Solutions has unmetered bandwidth but fair-use clauses that could throttle an API feed serving multiple clients.
- R2 pricing: $0.015/GB-month Standard storage, Class A ops $4.50/million (writes/lists), Class B ops $0.36/million (reads). Egress to internet is free.
- Free tier: 10 GB-month storage, 1M Class A, 10M Class B ops/month.
- Initial approach: pipe data from home connection, migrate to R2 when the app scales.
- Related: MetaSecDev LLC DUNS expedited (ordered 2026-11-28, ~8 business days). Apple Developer org enrollment blocked on US passport region error — needs manual Developer Support review. App: threat intel data with subscription pay tiers, TestFlight first, then App Store review.
