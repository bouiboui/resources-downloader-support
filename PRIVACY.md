# Resources Downloader privacy policy

Last updated December 27, 2026

This policy covers the Resources Downloader extension for Chrome and its Pro
license service. They are published by Julien Bouisset, a sole trader in France
who does business as Very Interesting. The Chrome Web Store shows the publisher
as cod3.net.

The version on the Chrome Web Store is 0.1.4. Versions 0.1.0 to 0.1.3 handle
page data in the same way. Their license differences are listed under
[Network services](#network-services). To check your version, open Chrome's
**Extensions** page and choose **Details** for Resources Downloader.

Resources Downloader processes page resources in your browser. It does not
collect product analytics and does not sell personal data.

## When a scan starts

Opening the side panel on a page starts a scan automatically. If the panel
still has results for that page, it shows them instead. This first scan does
not reload the page.

**Reload & rescan**, **Auto-scroll** and **Multiple pages** start only when you
choose them.

A scan reads the page address and title, and the addresses of the files that
the page uses or links to. It also reads file details such as type, size, width
and loading time. An address can include a query string. Some addresses, called
data URLs, contain the file itself.

## Network observation

During Reload & rescan, Auto-scroll and Multiple pages, the extension also
observes completed HTTP(S) requests in the tab being scanned. It uses the
address, type, status and time of each request. It does not read request bodies,
response bodies, cookies or authentication headers. It does not block or change
network traffic.

Observation of a tab stops when its scan ends or the tab closes, and after five
minutes at the latest. **Closing the side panel does not stop it.** A Multiple
pages collection can also continue after you close the panel.

## The Resources tab in Chrome DevTools

This tab is separate from the side panel.

- The first time you open **Resources** in a DevTools window, the extension
  reloads the inspected page. You can lose text that you typed in a form.
- The extension then lists requests as they finish. It continues to listen when
  you switch to another DevTools tab. Close DevTools to stop it.
- Chrome gives the extension a record of each request. This record can include
  headers and cookies. The extension uses only the address, file type, size,
  status and duration.
- The list stays in memory. It is not saved.

## Requests to websites

The panel loads a preview of each image in the list. This contacts the sites
that host the images, before you select a file. It can include images that the
page links to but has not loaded.

Downloads, retries and ZIP files also request files from their sites. To create
a ZIP, the extension reads the contents of the files you selected. This happens
in Chrome.

Multiple pages opens only the addresses you paste. It uses temporary inactive
tabs and closes each tab after the scan. These are normal page visits. They can
use your signed-in sessions and appear in your browser history.

The sites you contact can see your IP address, as with any web request. Chrome
may send them your existing cookies.

Reports and Clean ZIP manifests can contain page titles and full addresses.
Check them before you share them. **Copy URLs** writes the selected addresses to
your clipboard.

## What is stored in your browser

**Session storage** (`chrome.storage.session`) holds the tab number, the page
title and address, the file list and the state of a current scan. With Multiple
pages, it also holds the title and address of each collected page.

- It stays after you close the side panel, so that you can reopen your results.
- If you go to another page in the same tab, the extension clears the file list
  and saves the new page's title and address in place of the old ones. This
  happens even when the side panel is closed. It applies only to tabs where you
  have used the side panel.
- It is deleted when you close the tab. Chrome also clears it when Chrome
  restarts, or when the extension is updated, reloaded or disabled.

**Local storage** (`chrome.storage.local`) can hold:

- your file naming choice and saved site setups. A setup includes the site
  hostname, filters, naming choice, date and any search term you save;
- the state and dates of the one-time free trial;
- if you activate Pro, an encrypted record with your license key, activation ID,
  product variant ID, status and last check dates.

**IndexedDB** holds the encryption key for the Pro record. This key cannot be
exported. It stays in the extension's private storage until you clear the
extension's data or uninstall it.

The extension does not create a local or remote analytics profile. It does not
keep event totals, active-day history or a log of the pages you visit.

## Network services

The extension does not upload browsing history, scanned page contents or
downloaded files to the publisher. Resources Downloader connects to:

- **The websites** that you scan or download from, as described above.
- **Stripe**, when you buy Pro. Checkout takes place on Stripe's page, outside
  the extension. Stripe processes the payment and sends a signed confirmation to
  the license service. After payment, the receipt page sends the checkout session
  identifier to the license service to show your key.
- **The license service**, hosted on Cloudflare.
  - To activate Pro, the extension sends your license key and a random browser
    label. To check or deactivate Pro, it sends your key and activation ID. It
    uses HTTPS.
  - A saved license is checked when the panel opens, when your connection
    returns and when you choose to refresh it.
  - The license database keeps the payment reference, hashes of the checkout
    session and license key, activation IDs, dates, and refund and email delivery
    status. It does not store your email address or your readable key.
  - Cloudflare receives your IP address, as with any web request.
- **Cloudflare Email Sending**, when license email delivery is enabled. The
  license service sends it your checkout email address and license key to
  deliver your purchase.
- **The publisher's policy and support pages**, hosted on Cloudflare, when you
  open their links in the extension.

**Keys bought through Lemon Squeezy.** The license service also checks these
keys. Existing activation IDs and hashed license keys were imported to preserve
your access. Version 0.1.2 and later do not send keys to Lemon Squeezy.

**Versions 0.1.0 and 0.1.1** can still contact Lemon Squeezy. Version 0.1.0 sends
it any license key you enter. Version 0.1.1 sends it only keys bought through
Lemon Squeezy. The reply can include purchaser details, which stay in memory.
Those versions do not store the purchaser's name or email. Update the extension
to use the current service.

## Pro license

A license covers up to three active browsers. Deactivate Pro in a browser to
free its place.

Each successful online check allows up to 30 days of offline use. If a license
is disabled or fully refunded, Pro is removed at the next online check. A
browser that stays offline can keep Pro until the 30 days end.

## Chrome Web Store Limited Use

Resources Downloader's use of information received from Chrome APIs complies
with the Chrome Web Store User Data Policy, including the Limited Use
requirements. Page and resource data is used only to provide and improve the
extension's disclosed bulk-resource workflow. It is not used for advertising,
credit decisions, or unrelated purposes; is not sold; and is not made available
for human review unless a user deliberately provides specific information for
support or disclosure is required for security or law.

## Permissions

- `downloads` saves the files, ZIP archives and reports that you request. It
  also follows their progress and cancels them.
- `scripting` reads the list of files on a page and runs Auto-scroll and Multiple
  pages.
- `sidePanel` shows the panel beside the page.
- `storage` keeps the session and local data described above.
- `webRequest` observes completed requests in a tab during Reload & rescan,
  Auto-scroll or Multiple pages.
- `http://*/*` and `https://*/*` access is needed because you can scan any site,
  and its files can be on other sites. It is also used to contact the license
  service.

The extension does not request access to browser history or cookies. It does not
use these permissions to bypass authentication, paywalls, DRM, download limits
or other access controls.

## Retention and control

- Scan data is temporary, as described above.
- You can delete saved setups in the panel.
- To remove all local data, clear the extension's data or uninstall it.
  Deactivate Pro first to free its place.
- Removing local data does not delete purchase and activation records in the
  license service. They are kept for delivery, refunds and support. They have no
  automatic deletion date. To ask about them, email
  [dev@cod3.net](mailto:dev@cod3.net).

## Support

For help, privacy questions, orders or refunds, email
[dev@cod3.net](mailto:dev@cod3.net). For an order or refund, include the order
number. Do not include your license key, receipt link, private page addresses or
downloaded content.

Material changes to this policy will be dated here and reflected in the Chrome
Web Store disclosure.

## Policy history

- December 27, 2026: named the publisher, changed the contact address and
  explained the automatic first scan, image previews, the DevTools tab, what
  happens after the side panel closes, and license checks.
- December 12, 2026: previous version.
