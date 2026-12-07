# octowave Legal Documents

This repository hosts the static legal/policy pages for the Android app
**octowave** (`com.eightsoundhealing.app`; Play listing title
*octowave: Sleep, Focus & Bible*), published on Google Play by **MagicJohn**.

## Pages

| Path | Purpose |
|---|---|
| `index.html` | Menu landing page |
| `privacy.html` | Privacy Policy (개인정보처리방침) |
| `terms.html` | Terms of Service (이용약관) |
| `account-deletion.html` | Account Deletion request page (Google Play data-safety requirement) |

## Why GitHub Pages?

These pages must remain accessible to Google Play's automated and manual
policy review at all times. Hosting them as static files on GitHub Pages
gives us high availability at zero cost, decoupled from the app's backend infra.

## URLs (live)

GitHub Pages is active for this repository (`main` branch, repository root)
and republishes automatically on every push.

```
https://mjyh2000-star.github.io/octowave-policies/                       (menu)
https://mjyh2000-star.github.io/octowave-policies/privacy.html
https://mjyh2000-star.github.io/octowave-policies/terms.html
https://mjyh2000-star.github.io/octowave-policies/account-deletion.html
```

Use the last two URLs in Play Console:
- **App content → Privacy Policy** → `privacy.html` URL
- **App content → Data safety → Account deletion link** → `account-deletion.html` URL

## How to update

1. Edit the HTML file directly on GitHub, or push a commit from a local clone.
2. GitHub Pages auto-rebuilds within about a minute; check the commit's
   `pages build and deployment` run, then open the URL.
3. Update the `Last Updated` date in `privacy.html` whenever the policy text changes.
4. If the change is material (e.g. a new data type collected, or a new ad SDK),
   re-submit to Google Play via *Policy → Privacy policy → Save* to trigger
   re-review, and update the Data safety form to match.

## Contact

- Developer: MagicJohn
- Email: mjyh2000@gmail.com
- Google Play: <https://play.google.com/store/apps/details?id=com.eightsoundhealing.app>
