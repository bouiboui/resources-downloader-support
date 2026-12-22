# Resources Downloader privacy policy

Last updated December 12, 2026

Resources Downloader is designed to process page resources locally in your
browser. It does not collect product analytics and does not sell personal data.

## What the extension processes

When you start a scan, Resources Downloader can inspect the current page and
observe HTTP(S) resources loaded while that user-requested scan is active. It
uses this information to show previews, filters, file metadata, and download
choices. Multi-page collection opens only the URLs you paste, in inactive tabs,
and closes those tabs after scanning.

Network observation is limited to completed-request metadata for the captured
tab. The extension does not read request bodies, response bodies, cookies, or
authentication headers, and it does not modify network traffic.

The extension temporarily stores current page titles, page URLs, resource URLs,
and scan results in `chrome.storage.session` so the side panel can survive a
service-worker restart. This session data is removed when the target tab closes
and is not sent to an analytics service.

The extension can store the following in `chrome.storage.local`:

- filter, naming, and saved site-setup preferences, including the site hostname
  and any search term you explicitly save;
- a one-time free-trial state;
- an encrypted Pro license key, activation instance ID, product
  variant ID, and last validation date when you activate Pro. The encryption
  key is non-extractable and kept separately by the browser in the extension's
  private IndexedDB storage.

The extension does not create a local or remote analytics profile. In
particular, it does not persist event totals, funnel milestones, active-day
history, page URLs, filenames, downloaded-file metadata, or file contents for
product measurement.

## Network services

Resources Downloader connects to:

- the pages and resource URLs you choose to scan or download;
- Stripe Managed Payments when you buy Pro. Stripe processes payment and sends a signed confirmation to the publisher. The license service on Cloudflare keeps the payment reference, hashes of the checkout session and license key, browser activation identifiers and timestamps for fulfillment, refunds and support. Your key and instance identifier are transmitted over HTTPS for license operations. When license email delivery is enabled, the license service sends your checkout email address and license key to Cloudflare Email Sending to deliver your purchase. The license database does not store your email address or plaintext key. No page or file data is needed.
- The same license service when you use a previously issued key. Existing activation IDs and hashed license keys were imported to preserve your access. Version 0.1.2 and later do not send keys to Lemon Squeezy.
- Older versions (0.1.0 and 0.1.1) can still contact Lemon Squeezy for legacy license operations. Its API can return purchaser details in memory. Those versions do not store the purchaser's name or email. Update in place to use the current service.
- The publisher’s site when you read these policies and GitHub if you open a public support issue.

The extension does not upload browsing history, scanned page contents, or
downloaded files to the publisher.

## Chrome Web Store Limited Use

Resources Downloader's use of information received from Chrome APIs complies
with the Chrome Web Store User Data Policy, including the Limited Use
requirements. Page and resource data is used only to provide and improve the
extension's disclosed bulk-resource workflow. It is not used for advertising,
credit decisions, or unrelated purposes; is not sold; and is not made available
for human review unless a user deliberately provides specific information for
support or disclosure is required for security or law.

## Permissions

The extension uses:

- `downloads` to save only files, ZIP archives, manifests, and failure reports
  that you explicitly request;
- `scripting` to inspect a selected page and perform an Auto-scroll or
  multi-page scan that you start;
- `sidePanel` to keep the review, filtering, selection, and progress interface
  beside the selected page;
- `storage` for the temporary session state and local preferences, saved
  setups, trial state, and encrypted license state described above;
- `webRequest` to observe completed HTTP(S) resource requests only while a
  user-requested capture is active for a specific tab;
- `http://*/*` and `https://*/*` host access because a selected page and its
  downloadable resources can be on different origins, and multi-page scans can
  include arbitrary HTTP(S) URLs that you paste.

The extension does not request access to browser history or cookies, does not
block or alter network requests, and does not use these permissions to bypass
authentication, paywalls, DRM, download limits, or other access controls.

## Retention and control

Session scan data is temporary. Saved setups can be deleted in the extension.
You can remove all local data by clearing the extension's storage or
uninstalling it. Pro can be deactivated from the license dialog before clearing
local data so the activation becomes available for another browser.

A successful online license validation starts a 30-day offline grace period.
If a license is later disabled or refunded, Pro is removed at the next online
validation. A device that remains offline can retain cached access only until
that grace period expires.

## Support

Use the [support page](https://github.com/bouiboui/resources-downloader-support/issues/new)
for product issues or email [resources-downloader@cod3.net](mailto:resources-downloader@cod3.net), but never post
license keys, private page URLs, order details, or downloaded content in a
public issue. For order or refund matters, use email or reply to the private
contact information in your payment receipt.

Material changes to this policy will be dated here and reflected in the Chrome
Web Store disclosure.
