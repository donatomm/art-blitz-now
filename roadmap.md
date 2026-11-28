# Roadmap

- [x] Remove the `x-octo-marker` test line from trigger-deploy and redeploy it
- [x] Restore the 7 safety script entries in package.json so the GitHub safety gate can run again
- [x] Diagnose the deploy complaint — resolved: "Sync & Deploy" reaches Vercel and updates the live site
- [x] prebuild.ts line 110: `hero_cta_text` uses `??` so an emptied Admin Panel text stays empty (no button flash on the pre-built homepage)
- [x] Hero: no fixed height on phones (CSS only) so the trust bar sits about 16 px under the blue text box; computers unchanged
- [ ] Decide the safety gate contract: the judge still expects the two article addresses to serve the article, while `vercel.json` sends both to `/blog`. The check is RED on 8 discoverability findings, and its own test suite asserts it must be GREEN against the checked-in `vercel.json`. Reaching green needs either explicit rewrites back in `vercel.json` (owner forbade touching that file) or protections removed from the judge (owner decision needed).
- [ ] 6 visible sizes have no exact Stripe mapping (`CATALOG_MISSING_STRIPE_MAPPING`, pre-existing) — decide whether to fix
- [ ] Review dependency security warnings reported on November 28, 2026 (134 total: 1 critical, 52 high, 67 moderate, 14 low), prioritizing proxy-addr in the Lovable helper, admin spreadsheet dependency xlsx, and transitive ws/zod. Revalidate the audit and affected usage before proposing updates; run the full safety check if approved. No package or code changes without explicit owner permission; preserve deployment guards and leave safety test 33 red as instructed.
