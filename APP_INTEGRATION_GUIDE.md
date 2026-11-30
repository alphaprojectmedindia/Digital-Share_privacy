# Digital Share — In-App Legal & Privacy Integration

## Project context
- Mobile client: Flutter (Android release currently in scope; iOS work is paused until explicitly resumed).
- Backend: ASP.NET Core 8 Web API.
- Database: MySQL 8.0.
- Product: Digital Share by Medindia4u.com.
- Privacy contact: info@medindia.net.
- Public legal centre target: https://digitalshare.medindia.net/legal/
- Privacy Policy target: https://digitalshare.medindia.net/legal/privacy-policy.html

## Suggested Settings information architecture
1. Account
2. Security & Privacy
3. Your Data
4. Legal
   - Privacy Policy
   - Terms & Conditions
   - Data Retention
   - Third-Party Services
   - Delete Account (only if the corresponding workflow is implemented and tested)
5. About Digital Share

## Registration and policy presentation
- Show links to the Privacy Policy and Terms before account creation.
- If acceptance of Terms is required, use an affirmative, unselected-by-default control.
- Present privacy information clearly; do not treat a privacy notice acknowledgement as blanket consent for every processing purpose.
- Obtain separate consent for optional processing where required.
- Do not bundle marketing consent with essential account terms.
- If acceptance records are required, store the exact document version and timestamp only after an explicit user action.

## Backend and database guidance
The previous draft schema and endpoint suggestions used PostgreSQL and were not implementation facts. This project uses MySQL 8.0. Any future legal-acceptance or privacy-request schema must be designed for the actual MySQL schema, existing user-key type, authentication model and migration conventions. Do not add endpoints or tables as part of simply linking the public legal pages.

## Public URLs
- Privacy Policy: https://digitalshare.medindia.net/legal/privacy-policy.html
- Terms: https://digitalshare.medindia.net/legal/terms-and-conditions.html
- Data Retention: https://digitalshare.medindia.net/legal/data-retention.html
- Third-Party Services: https://digitalshare.medindia.net/legal/third-party-services.html

## Security requirements for any future privacy API
- Authorize every endpoint against the authenticated user.
- Never accept a user ID from the request body as authority for whose data to modify.
- Re-authenticate before destructive account deletion.
- Revoke refresh tokens, sessions and other credentials.
- Delete or de-identify account-linked rows and files according to documented retention rules.
- Ensure backups expire under a documented backup lifecycle.
- Use idempotent deletion jobs and audit completion without logging sensitive payloads.
- Return a clear pending/completed state; do not claim immediate deletion if asynchronous cleanup remains.

This is an integration guide, not a claim that these endpoints, consent records or deletion controls already exist.
