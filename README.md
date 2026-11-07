# Meetbell website (legacy copy)

The first public pages for Meetbell (meeting reminders that fly), served by GitHub Pages at
<https://abhi10304.github.io/meetbell-site/>.

**Meetbell's home is now <https://meetbell.accessisight.com/>** (repository meetbell-home). Every page here names its
twin there as canonical (`<link rel="canonical">` and `og:url`), so search engines show the home domain. New pages go
on the home domain only.

This copy stays online, unchanged in place, because other things depend on it:

| File | Who uses it |
| --- | --- |
| `version.json` | The daily version check of the copies downloaded from the website (src/main/env.js `SITE`). Bump it only once the new installer is on the website. |
| `approved.html` | Microsoft's admin approval returns here (the Entra app's redirect URI). |
| `for-it.html` | The "Ask IT" e-mail and the app link to it. |
| `demo.ics` | A sample calendar for demos. |
| `google39cb00ef8223d8fe.html` | Google Search Console's ownership check. |

So never redirect, noindex or robots-block anything here. `index.html` and `privacy.html` keep the home domain's text
(change the privacy policy in both repositories together).

The app itself is not in this repository.
