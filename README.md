# OpenHours website

Static landing, support, and privacy pages. GitHub Actions publishes `public/` to GitHub Pages on pushes to `main`.

To activate the App Store button, add the real `href` to `.app-store` in `public/index.html` and remove `aria-disabled="true"`. Until then it has no navigation target.

The website has no dependencies, tracking, or forms. The support email is a `mailto:` link. Confirm the mailbox works before submission.

App Store URLs after publication:

- Privacy: `https://openhours.fyi/privacy.html`
- Support: `https://openhours.fyi/support.html`

Pricing decision: US $4.99, paid upfront, no subscription or IAP, no scheduled increase. The website does not change App Store Connect pricing.

The privacy text in `public/privacy.html` must match the bundled `OpenHours/Support/PrivacyPolicy.md` in the app repository. Review both when data practices change. These pages are not live until the publishing workflow succeeds.
