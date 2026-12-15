# Snapentra website
Static official website for Stralen Digital LLC. No build command, backend or database.

## GitHub / Netlify
Repository: `snapentra-website`. Description: Official Snapentra Android app website, privacy policy, terms, data deletion and support by Stralen Digital LLC.
Upload the contents of this folder to repository root. In Netlify import the GitHub repository, select main, leave build command empty, publish directory `.`. HTTPS is managed by Netlify. Set a site name and use its actual URL in Play Console. No domain purchase required.

## Release gates — owner must complete
- Confirm actual app behavior against all public pages, especially consent, SDK collection, backup exclusions, deletion paths, OCR and language availability. These pages are based on the development specification, not an audited APK. Adjust privacy policy to actual SDKs, retention, audience and jurisdictions. Confirm legal basis and business details with appropriate counsel.
- Add verified public business address and phone to developer.html as appropriate; supply required verified organization details in Play Console. Do not invent them. Confirm trader declaration and self-certification; Google states deadline February 1, 2027.
- Add exact AdMob authorized seller line to app-ads.txt (currently comment only). Verify crawler after linking developer website. No production IDs supplied.
- Add actual Google Play listing link to homepage after publication; no fake download link included.
- Add actual privacy URL to app and Play Console; terms URL to trader declaration; data deletion URL if appropriate. No accounts means account-deletion requirement does not apply, but complete Data safety questions accurately including SDKs.
- Test every live URL in incognito, HTTPS, mobile layout, and app-ads.txt plain text. No login or geo restrictions on legal pages.
- Update policy date on substantive changes. English website only; app language support is separate.

## URL mapping
`/` developer website; `/privacy-policy.html` privacy; `/terms.html` terms; `/data-deletion.html` deletion; `/developer.html` trader; `/contact.html` support; `/app-ads.txt` authorized sellers.

## Official references (checked 15 Dec 2026)
- https://support.google.com/googleplay/android-developer/answer/10144311
- https://support.google.com/googleplay/android-developer/answer/13327111
- https://support.google.com/googleplay/android-developer/answer/17594752
- https://support.google.com/googleplay/android-developer/answer/13628312
- https://support.google.com/admob/answer/9363762
