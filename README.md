# guavas-and-goblins-support

Draft support and legal pages for Guavas & Goblins. Preview locally from this repository:

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Open http://127.0.0.1:8080.

Before enabling GitHub Pages and entering the support/privacy URLs in App Store Connect:

- Replace all bracketed draft fields with the legal publisher, effective dates, and confirmed contact address. Use a working email link.
- Confirm local saves, backup behavior, age rating, intended audience and whether any analytics, crash reporting, accounts or cloud services are included.
- These pages describe version 1.0, which shows no ads. The Google Mobile Ads SDK is in the app but not started, so confirm the Release build makes no ad requests before publishing the no-ads and no-tracking statements. Match the App Store privacy label.
- Before the release that turns on AdMob banner ads, restore the advertising sections: name Google AdMob, the data it collects and why, consent choices, retention and deletion routes. Publish them before that version goes live.
- Confirm Apple's standard app EULA will be used and review the terms for the publisher's jurisdiction and distribution markets.
- Publish the repository root through GitHub Pages, verify all three public HTTPS URLs, and add the privacy policy to both the app and App Store Connect.

Reference: [Apple App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/), [User Privacy and Data Use](https://developer.apple.com/support/user-privacy-and-data-use/), and [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).
