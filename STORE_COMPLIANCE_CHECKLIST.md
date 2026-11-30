# Digital Share — Store Privacy & Account-Deletion Checklist

## Public policy URL
- [ ] Publish the complete website over HTTPS at `https://digitalshare.medindia.net/legal/`.
- [ ] Confirm `https://digitalshare.medindia.net/legal/privacy-policy.html` returns HTTP 200 without authentication or geographic restrictions.
- [ ] Add the same Privacy Policy URL inside the Android app and Google Play Console.
- [ ] Keep the store disclosures, app permissions, SDK inventory and public policy consistent.

## Google Play
- [ ] Complete Data Safety using the actual released app, SDK and backend behaviour.
- [ ] Declare data collection, sharing, purposes, optionality, encryption in transit and deletion practices accurately.
- [ ] If users can create accounts, provide an in-app account deletion path and a public web resource through which users can request deletion.
- [ ] Verify deletion covers associated account data, with documented lawful/security retention exceptions.
- [ ] Do not claim deletion is immediate if asynchronous cleanup, backups or provider-side copies remain.

## Account deletion status
The uploaded legal package does not prove that a complete in-app account-deletion workflow or public deletion-request webpage is implemented. Verify the production app and backend before declaring compliance. The privacy email is a contact route, but do not assume it alone satisfies every store requirement.

## Third-party and data verification
- [ ] Confirm Gemini API account/service terms, configuration, data handling and processing location.
- [ ] Confirm which scan-image storage provider is enabled in production (R2 or private local storage).
- [ ] Confirm active SMTP provider and account configuration.
- [ ] Confirm Hostinger data-centre region and applicable subprocessors.
- [ ] Confirm retention periods for account data, saved cards, scan images, logs and backups.
- [ ] Confirm deletion propagation for MySQL, object storage, temporary files, logs, backups and third-party processors.
- [ ] Review all SDKs and permissions in the exact release APK.

## Official references
- Google Play User Data policy: https://support.google.com/googleplay/android-developer/answer/10144311
- Google Play account deletion: https://support.google.com/googleplay/android-developer/answer/13327111
- Apple App Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Apple App Privacy details: https://developer.apple.com/app-store/app-privacy-details/

This checklist is operational guidance, not a certification of store compliance.
