# Keine Eile – website

The website of **Keine Eile**, an iPhone app for Vienna's public transport. It combines Wiener Linien live departures with the walk to the stop and tells you when to leave.

**Live:** https://sebastiaan-arnold.github.io/KeineEile/

**App Store:** https://apps.apple.com/at/app/keine-eile/id6829682670

| Page | English | German |
|---|---|---|
| Home | [index.html](index.html) | [de/index.html](de/index.html) |
| About | [about.html](about.html) | [de/ueber.html](de/ueber.html) |
| Version history | [versions.html](versions.html) | [de/versionen.html](de/versionen.html) |
| Support: guides, troubleshooting, FAQ and contact | [support.html](support.html) | [de/support.html](de/support.html) |
| Privacy policy | [privacy.html](privacy.html) | [de/datenschutz.html](de/datenschutz.html) |
| Legal notice | [imprint.html](imprint.html) | [de/impressum.html](de/impressum.html) |

Screenshots for the guides are in `images/guide/` (`en-` and `de-` versions, taken in the iOS simulator).

`guides.html` and `de/anleitungen.html` only forward to the support page (the guides moved there in November 2026), so old links keep working.

The App Store badges in `images/badges/` are Apple's official artwork ("Download on the App Store" / "Laden im App Store"), downloaded from Apple's marketing tools and used unchanged.

**With every app release:** add the version to `versions.html` and `de/versionen.html` (the newest at the top, with the "Current version" label), and update the version on both home pages, `softwareVersion` in their structured data, `llms.txt` and the sitemap date.

Plain HTML and CSS, served by GitHub Pages from the `main` branch. No build step, no cookies, no tracking.

Keine Eile is an independent app and is not made, endorsed or checked by Wiener Linien. Departure data: [Wiener Linien open data](https://www.wienerlinien.at/open-data), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Contact: [support@keineeile.app](mailto:support@keineeile.app)

© 2026 Sebastiaan Arnold. All rights reserved; see [LICENSE](LICENSE).
