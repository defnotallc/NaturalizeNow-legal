# Privacy Policy — NaturalizeNow

**Last updated: December 16, 2026**

NaturalizeNow ("the App") is operated by Definitely Not A LLC ("we," "us," or "our"). This Privacy Policy explains what information we collect, how we use it, and your rights regarding that information.

---

## 1. Information We Collect

### a. Information You Provide (Stored On-Device Only)

The App allows you to optionally build a profile to personalize your N-400 interview practice. This includes:

- Full name, date of birth, country of birth
- Marital status, employment information, and other N-400 preparation fields
- A scheduled interview date for countdown reminders

**This information is stored on your device.** The profile itself is written to a JSON file in the app's private Application Support directory; smaller settings and study progress are stored in Apple's UserDefaults. It is never transmitted to our servers and never shared with third parties.

**iCloud sync.** If you are signed in to iCloud, the App actively synchronises a subset of your data through Apple's iCloud Key-Value Store so it is available on your other devices: civics study progress, streak, favorites/bookmarks, your saved question notes, and study preferences. This is stored in *your* personal Apple ID storage — we have no access to it and it never reaches our servers. Your N-400 profile, appointments, and tracked document dates are **not** synced; they stay on the single device where you entered them. To stop syncing, sign out of iCloud or disable iCloud Drive for the App in iOS Settings.

> ⚠️ Do not enter your Alien Registration Number (A-Number), Social Security Number, or any other sensitive government identifiers into the App. The profile is for interview practice only.

### b. Content Updates (Network Request)

Some civics answers change over time — the names of current officeholders, and the N-400 filing fee. So that the App can stay correct without shipping an update, it requests a small public JSON file from our public content repository on GitHub each time it launches:

`https://raw.githubusercontent.com/defnotallc/NaturalizeNow-legal/main/content/civics-overrides.json`

- The request is anonymous. It carries no account, no identifier, and no information about you or your profile.
- Like any web request, it necessarily reveals your device's IP address and standard connection details to GitHub (owned by Microsoft), which serves the file. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
- If the request fails, or you are offline, the App simply uses the answers bundled inside it. The feature is not required to use the App.
- We do not operate a server and receive no logs from this request.

### c. Location Information

If you use the **USCIS Office Finder** feature and grant location permission, the App accesses your approximate location to identify nearby USCIS field offices. Location data is:

- Processed on-device only
- Never transmitted to our servers
- Discarded when you close the feature

You can revoke location access at any time in iOS Settings.

### d. Advertising Data (Non-Premium Users Only)

The free version of the App displays ads served by **Google AdMob** (Google LLC). AdMob may collect:

- Advertising identifiers (IDFA), only if you allow tracking in Apple's App Tracking Transparency prompt
- General device information (device model, OS version, language)
- Aggregated usage signals for ad targeting

Where you allow it, this advertising identifier is used for third-party advertising and is declared as tracking in the App's privacy manifest. If you decline, the App works the same and ads are not personalized. The App shows Google's consent prompt where required by region, and you can change your ad preferences from the About section. Premium users (monthly or lifetime purchase) see no ads and AdMob is not active for their sessions.

For details on Google's data practices, see: [Google Privacy Policy](https://policies.google.com/privacy)

### e. Purchase Information

In-app purchases (monthly subscription and lifetime purchase) are processed entirely by Apple via StoreKit. We do not receive or store your payment information. Apple's privacy policy governs purchase data: [Apple Privacy Policy](https://www.apple.com/legal/privacy/)

### f. Crash Reports and Analytics

The App does not include any third-party analytics SDK. We do not collect crash reports, session data, or usage analytics beyond what Apple provides in App Store Connect aggregate reports.

The App does keep a few **counters on your device** — which civics categories and study modes you use, and how many study sessions you have completed — purely to power the in-app "Usage Insights" screen. These never leave your device, are not sent anywhere, and you can view or erase them yourself at any time in Settings → Your Usage Insights.

The App also adds your civics questions and document guides to **Spotlight**, iOS's on-device search index, so you can find them from your home screen. This index is maintained by iOS on your device and is not shared with us.

---

## 2. How We Use Information

| Data | Purpose |
|---|---|
| On-device profile | Personalizes interview answer drills within the app |
| iCloud-synced study data | Keeps progress, bookmarks and notes consistent across your own devices |
| Content-update request | Keeps officeholder answers and filing fees current between App Store releases |
| Location | Finds nearby USCIS offices (on-device calculation only) |
| IDFA / AdMob data | Serves and measures ads for free users (personalized only if you allow tracking) |
| Purchase receipts | Verifies premium entitlement via StoreKit |

---

## 3. Data Sharing

We do not sell, rent, or share your personal information with third parties, except:

- **Google AdMob** — ad serving for free users (subject to your ATT consent)
- **Apple** — purchase processing, App Store operations, and iCloud sync of your own study data to your own devices
- **GitHub (Microsoft)** — serves the public content-update file described in section 1(b); the request is anonymous but, like any web request, exposes your IP address
- **Legal requirements** — if required by law, regulation, or valid legal process

---

## 4. Data Retention and Deletion

All profile data lives on your device. To delete it:

1. Open the App → Profile tab → scroll to bottom → **Reset All Profile Data**
2. Study progress, bookmarks and usage insights can each be reset from Settings
3. Or delete the App from your device entirely

Data that has synced to iCloud lives in your own Apple ID storage. Deleting the App removes its local copy; to clear the synced copy as well, use iOS Settings → your name → iCloud → Manage Account Storage.

We do not retain copies of your data on any server — we do not operate one.

---

## 5. Children's Privacy

The App is not directed at children under 13. We do not knowingly collect personal information from children under 13. If you believe a child has provided information through the App, contact us at naturalize@defnota.com.

---

## 6. International Users

The App is designed for use in the United States. If you use the App from outside the U.S., your data (device-local and AdMob) may be subject to different legal standards. Google AdMob applies GDPR and other regional consent frameworks where required.

---

## 7. Your Rights

Depending on your jurisdiction, you may have rights to access, correct, or delete personal information. Because we do not store your data on our servers, you can exercise these rights directly on your device. For AdMob data, contact Google at [myaccount.google.com](https://myaccount.google.com).

---

## 8. Changes to This Policy

We may update this Privacy Policy from time to time. The updated version will be posted at this URL with a revised "Last updated" date. Continued use of the App after changes constitutes acceptance.

---

## 9. Contact Us

Questions about this Privacy Policy? Contact us at:

**Email:** naturalize@defnota.com
**App:** [NaturalizeNow on the App Store](https://apps.apple.com/us/app/naturalizenow/id6779288586)
