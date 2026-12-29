# Legal release gate (draft, 29 December 2026)
Do not merge or deploy before all release blockers are resolved. Draft pages contain placeholders and must not be presented as final policies.

## Provider
- Confirm full legal name and lawful current provider address; Czech private person currently, no invented registration or tax numbers.
- Confirm country of establishment, status of own software licensing vs advertising/online service, registration, tax and social/health obligations before commercial activity. Verify Google Play trader and payments profile status; brand name cannot replace mandatory legal identity. Avoid any home-address disclosure outside mandatory contexts. No private phone unless required; use business contact if allowed.
- Confirm support@aptario.de operational and who provides mail hosting.

## Technical release gates
- Inventory every network endpoint, personal data field, SDK, permission, storage and third-party recipient; document basis, retention and deletion. Check processor agreements, international transfers and safeguards. Verify backups and removal semantics.
- Fix full account AND guest-data deletion; include identity/device links, matches/friends, learning, rankings, reports/metrics, backups, tokens and local device data where applicable. Preserve only legally justified data or irreversible anonymous aggregates. Test with synthetic profiles only.
- Check public profiles, rankings; restrict personal data; implement reporting, blocking and moderation with review. Test authorization, rate limits, secure transport, recovery and account linking.
- Age groups: actual Kiddy/Teens content, GDPR/child-consent country rules, Google Families/COPPA applicability, neutral age screen, appropriate content, adult consent and controls; no ad IDs or targeted ads for children/unknown age; keep ads disabled until checked. Verify actual monetization and consumer rules before real purchases.
- Add in-app website privacy/imprint/terms/deletion access in DE/EN; confirm public, non-geofenced policy URL; complete Play Data safety and target audience/rating accurately.
- Rights handling, support workflow, incident response, internal processing records, licenses for questions/images/assets.

## References
- GDPR: https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng
- Czech trade office: https://en.brno.cz/en/w/trade-licence-for-eu-citizens-
- Google Play user data: https://support.google.com/googleplay/android-developer/answer/10144311
- Google Families: https://support.google.com/googleplay/android-developer/answer/9893335
- Google account deletion: https://support.google.com/googleplay/android-developer/answer/13327111
- GitHub Pages hosting: https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
