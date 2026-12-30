# Resources Downloader privacy policy

Last updated 30 December 2026

## Publisher and data controller

Resources Downloader is listed as cod3.net on the Chrome Web Store. The French sole trader operating under the registered trade name **Very Interesting** publishes Resources Downloader and controls the personal data used for Pro licensing and customer support.

[Publisher’s legal identity and contact details](https://cod3.net/mentions-legales/)

For privacy questions or requests about your data, email [support@veryint.com](mailto:support@veryint.com).

## Which version are you using?

**Chrome Web Store release 0.1.5** is the version available on 30 December 2026. Version 0.1.4 also uses the list view. In both versions, opening Resources in DevTools for the first time reloads the page. Save any edits first.

**Versions 0.2.0 through 0.2.0.6 are previews.** The optional gallery, image renaming and changes to DevTools described below are not in the store release. In these builds Classic opens first on a new installation. Choose New panel for the gallery. To check your version, open Extensions → Manage extensions → Details in Chrome.

## What a scan reads

When you open the side panel on a page, it can restore a previous scan or scan automatically. A scan reads the page address and title, file links, embedded resources and loading information. Results can include full URLs with query strings, inline data URLs containing file contents, types, sizes, dimensions and timing. The panel uses these to list, sort, filter and preview files.

Reload scans, Auto-scroll and multi-page scans can also observe completed HTTP and HTTPS requests in the captured tab. The extension uses the address, type, status and timing.

From 0.2.0.2, closing the last side panel attached to a tab stops single-page network observation and navigation updates for that tab. A Multiple pages collection you already started can finish in its own temporary tabs. A request already sent to a site may finish after you close the panel.

## Resources in Chrome DevTools

From 0.2.0.2, opening Resources leaves the inspected page unchanged. While Resources is shown, it receives newly finished requests from Chrome DevTools. It uses the URL, MIME type, size, status and timing. Switching to another DevTools panel or closing Resources stops this listener. Switching back resumes observation without importing requests that finished while Resources was hidden. Entries already listed can stay in the panel until you close DevTools.

In previews from 0.2.0.2, choose **Reload to capture earlier files** to reload the inspected page and list requests made during that reload. Save any edits first. A reload can discard unsaved form entries.

When building the list, the extension does not read request bodies, response bodies, cookies, or authentication headers. It does not block or rewrite traffic. Fetching files or checking linked pages separately reads their contents as described below.

In 0.1.4, 0.1.5 and previews before 0.2.0.2, opening Resources for the first time reloads the inspected page automatically. Switching away can leave DevTools listeners active. Close DevTools to stop them. A side panel capture can also continue briefly after that panel closes.

## Requests, copies and downloads

Previews, image measurements, downloads and retries can request files from their original hosts or a redirect destination. This can happen before you select a file. In the preview gallery, filtering or sorting by dimensions can load images outside the visible area. Reloading and scrolling can make the page load more resources. Sites can see these requests and some requests, including normal browser downloads, may use your existing session.

ZIP creation and file comparisons run in Chrome. Clean ZIP compares the retrieved files to omit exact duplicates. From 0.2.0.1, the gallery can also flag duplicates among a limited set of files already read for a free ZIP. These versions can read a selected blob of up to 16 MiB from the current page to include it in a ZIP. Multi-page collection excludes blob URLs from temporary tabs.

Copying URLs writes them to your clipboard. Downloads, reports and manifests may contain page titles, full addresses, file details and private access links. Review these before sharing. Delete saved files, clear download and clipboard histories and check any backups or sync settings separately.

## Image names in preview builds

Batch renaming is off by default in 0.2.0.5 and on by default in 0.2.0.6 unless you have already chosen. Change it in Privacy & support. When enabled, the panel can match image addresses in the batch against the open page to find their order and alt text. This lets it suggest a name after selection or a free ZIP. Loading thumbnails can contact image hosts.

The preference and your choice to dismiss Pro suggestions stay in the extension’s localStorage. The pattern and alt text stay in panel memory. The ZIP can include these details in file names. Check them before sharing the archive. No usage statistics are sent.

## Checking links and opening tabs

In 0.2.0 and later, the new panel looks for pagination links on the current page. If you ask it to check them, it requests HTML from up to five links with the same scheme, host and port. It omits credentials and the referrer and rejects redirects. The destination still receives the requested path and query, which may themselves contain private tokens. The panel compares image addresses locally. This check does not open tabs or run scripts from the fetched HTML.

With Pro, Multiple pages opens the addresses you confirm in temporary background tabs, scans them and attempts to close each tab after processing. These are normal page visits. Pages may redirect, run scripts, use your sign-in and appear in browser history. The extension does not read Chrome’s history. Review the addresses before starting.

## What stays in Chrome

From 0.2.0.2, Chrome extension session storage keeps the tab identifier, last scanned address, resource URLs and scan metadata. This lets you reopen results for the same page. Multiple pages can also keep the addresses and titles of collected pages with those files. DevTools entries are kept separately in the panel's memory.

In those previews, while the side panel is attached, navigation can invalidate the list and update the page shown in the panel. The extension reads the current title for the interface and filenames. It does not keep a running record of tab titles. Closing the panel keeps the last results, but the extension stops following that tab's navigation. When you reopen the panel, it compares the current address with the last scan before reusing results. The background worker does not resume a single-page network capture from storage.

In 0.1.4, 0.1.5 and previews before 0.2.0.2, session storage can also hold capture state and the starting page's title. In those versions the extension can update a previously scanned tab's stored title and address after the panel closes.

The extension requests deletion of each tab's session records when the tab closes. Restarting Chrome or disabling, reloading or updating the extension clears extension session storage.

Local extension storage keeps the one-time Auto-scroll trial state and dates, your naming choice and any site setups you save. A setup includes the hostname, search text, filters, naming preset and update time. It can be applied again on that site. You can delete saved setups in the panel. Version 0.2.0 and later also save the panel choice in the extension’s localStorage. From 0.2.0.4, Chrome selects the interface language. A manual language choice is stored in the extension’s localStorage. Choosing Automatic removes it. No language preference is sent to the publisher. These preferences do not use Chrome Sync. Local settings and saved setups persist across restarts until changed, deleted or cleared with the extension’s data.

When you activate Pro, Chrome stores an encrypted record locally with the license key, browser activation ID, variant, status and check dates. A separate non-exportable encryption key is held in the extension’s private IndexedDB. Deactivate Pro before clearing extension data or uninstalling to release your activation. Removing local data does not erase purchase records.

## Payment and license checks

Stripe Managed Payments is the merchant of record for new Pro purchases. Checkout takes place outside the extension. Stripe sends the license service a signed notification that can include the payment and checkout references, amount, currency, payment status and checkout email. Refund and dispute notices can revoke access. The receipt page sends the checkout session ID to retrieve your key. The extension does not collect card numbers.

Cloudflare hosts the license service and its D1 database. You can retrieve your key on the private receipt page after payment. Save the key before closing the page. If automatic license emails are enabled, the license service also sends your checkout email address and key to Infomaniak for delivery. Earlier license emails used Cloudflare Email Sending. The license database does not store your email address or the plaintext key.

Activation sends the key and a random browser label over HTTPS. The service assigns an activation ID. Validation and deactivation send the key and activation ID. The panel can check a saved license when it loads, reconnects or you request a refresh. Without the checkout references we cannot issue a key. Without a key and the relevant activation details we cannot activate or validate Pro. You can use the free features without buying Pro.

The service checks the key, revocation status and three-browser limit. A successful check permits up to 30 days of offline access. An inactive key or an expired offline period disables Pro. If a check seems wrong, email support for a person to review it. These checks do not profile you.

Lemon Squeezy handled earlier orders. The license service uses migrated key hashes and activation identifiers to maintain access. Versions 0.1.0 and 0.1.1 may still contact Lemon Squeezy for legacy operations and receive purchaser details in memory.

## Why we use data and our legal bases

Under the EU General Data Protection Regulation (GDPR), the following rules apply to the publisher’s processing.

- **Providing the service (Article 6(1)(b)).** We use the data needed to perform your requested scans and downloads in Chrome, deliver your purchase, manage activations and refunds, and provide support for your license. This also covers steps you request before buying. The publisher does not receive your scan results unless you deliberately share them for support.
- **Legitimate interests (Article 6(1)(f)).** We use IP addresses, request metadata and limited payment records to protect the service, prevent repeated delivery or license abuse, and handle disputes. We use voluntary bug reports and general inquiries to answer you and fix problems. We use mail routing records and security alerts to troubleshoot delivery and protect the mailbox. You may object to these uses.
- **Legal obligations (Article 6(1)(c)).** We process necessary records to comply with applicable accounting and tax duties and to respond to data protection requests under the GDPR.

Cloudflare processes IP addresses and request information to deliver and secure the website and license service. Cloudflare Email Routing forwards messages sent to our support address to Infomaniak. Cloudflare can scan headers, content and attachments for spam, phishing and malware. Its delivery logs can include addresses, subject lines, times and routing results.

Infomaniak hosts the support mailbox and sends our replies. We use your email address, message, attachments and any order reference you provide to handle your request. We need a reply address to answer privately. Please leave personal details out of the subject line. When replying, remove any quoted license key or receipt link. If you choose a public GitHub issue, GitHub hosts your post and anyone can read it.

## How long we keep data

- **Licenses.** Payment references, hashes of checkout IDs and keys, and creation dates are needed while a lifetime license can be used or recovered. We need the minimum revocation record while a canceled key could otherwise be used again. The license service sets no automatic deletion date. Removing records when the needs below end requires manual review.
- **Browser activations.** We need an activation ID, payment reference and activation date while a browser occupies a license slot. Successful deactivation deletes that browser’s activation record from the live database. Uninstalling, clearing local data or receiving a refund does not delete it. After revocation, any remaining activation records require manual review once a refund or dispute is settled. If you lose access to a browser, contact support to release its slot. The 30-day offline limit does not erase server records.
- **Email delivery.** When automatic delivery is enabled, we use attempt and acceptance timestamps to prevent duplicate messages, limit attempts over rolling 24-hour and 32-day periods and investigate failures. These limits do not trigger deletion. After 32 days we need the record only while an order could trigger another delivery or an unresolved incident or dispute requires evidence.
- **Support.** We keep messages and attachments until we have resolved your request and finished any follow-up. We review them for deletion manually. If there is a dispute, we keep only the evidence needed until the applicable claim period ends or proceedings are resolved. Public posts follow GitHub’s own retention rules.
- **Privacy requests.** We need the request and our reply until the request is resolved. If we must demonstrate compliance, we retain only the necessary evidence for the applicable legal period.
- **Accounting.** Where French law requires us to keep accounting documents and supporting evidence, the period is ten years from the end of the relevant financial year. This does not apply to all support messages or browser records.

Infomaniak’s [mail terms](https://welcome.infomaniak.com/api/components/cgu/latest?id=38&locale=fr_FR) specify seven days of daily backups. Its [recovery guide](https://www.infomaniak.com/fr/support/faq/1203/service-mail-restaurer-un-compte-mail-pour-recuperer-des-e-mails-supprimes) says that upgrading the free plan may allow recovery of messages deleted within the previous 30 days. Removing a message from the mailbox does not immediately remove backup copies. Cloudflare keeps separate routing logs for delivery checks and abuse prevention. The [activity log](https://developers.cloudflare.com/email-service/observability/logs/) can still show routing details after we delete a message from our mailbox.

Cloudflare D1 keeps a rolling recovery history. After deletion from the live database, a prior copy may remain recoverable for up to 30 days through D1 Time Travel. For storage on your device, see What stays in Chrome.

## International transfers

Hosting, checkout, email and support may involve processing outside the European Economic Area (EEA), including in the United States. Where the European Commission has recognised adequate protection, transfers can rely on that decision. For the United States, the EU–US Data Privacy Framework applies only to covered transfers to participating certified organisations.

[Cloudflare’s data processing terms](https://www.cloudflare.com/cloudflare-customer-dpa/) provide for EU Standard Contractual Clauses and additional safeguards for restricted transfers. For details of a specific transfer or a copy of the applicable safeguards, email [support@veryint.com](mailto:support@veryint.com).

Infomaniak Network SA stores the support mailbox in Switzerland. The [European Commission recognises Switzerland as providing adequate protection](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en). This covers the transfer to Switzerland. Other countries involved in routing or delivery require their own safeguards.

Older correspondence and messages sent to previous contact addresses may still be held in Gmail. Google may also process security alerts sent to the administrative contact on file. A local check of the support inbox reads message identifiers and delivery headers. It sends a separate generic alert to Gmail without your address, subject, message, attachments or original headers. [Google’s transfer information](https://policies.google.com/privacy/frameworks) describes its international safeguards. Use the support address above for new requests.

Payment providers and public platforms also process data for their own purposes. [Stripe](https://stripe.com/privacy) for current purchases and [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) for public support and policy hosting describe their use of the framework and standard contractual clauses. For earlier purchases, [Lemon Squeezy](https://www.lemonsqueezy.com/privacy) describes safeguards including standard contractual clauses.

## Your data protection rights

Email [support@veryint.com](mailto:support@veryint.com) to request access, a copy, correction, erasure or restriction of processing. Where applicable, you can obtain data you provided in a portable format for automated processing based on contract or consent. You can object on grounds relating to your situation to processing based on legitimate interests. If consent is requested, you may withdraw it at any time without affecting earlier lawful processing.

We may ask for limited information to verify your identity if needed. Do not send a license key, receipt link or private page URL. We respond without undue delay and normally within one month. If a complex request or the number of requests requires more time, we will explain why within that month. We may take up to two additional months. Some records may need to be retained to meet a legal obligation or defend a claim.

You can complain directly to the [French data protection authority (CNIL)](https://www.cnil.fr/fr/adresser-une-plainte) or the supervisory authority where you live, work or believe an infringement occurred.

## Chrome permissions

- `downloads` saves files, ZIPs and reports, checks their progress and cancels jobs.
- `scripting` inspects pages and runs scrolling and collection tasks. Versions from 0.2.0.1 can also read selected page blobs. The optional gallery can detect pagination links.
- `sidePanel` shows results, previews, filters and progress.
- `storage` retains session results, settings, trial state and encrypted license information.
- `webRequest` observes completed requests for the tab being captured.
- `http://*/*` and `https://*/*` allow scans on the pages you choose, checks of linked pages and requests to other resource hosts and the license service.

The extension uses Chrome’s tab APIs to identify the target, reload pages when requested, manage temporary tabs and open checkout. It does not request the separate tabs, history or cookies permissions. It does not bypass authentication, paywalls, DRM or other access controls.

## Limited use and support

Resources Downloader does not upload browsing history, scanned page contents, or downloaded files to the publisher for processing. The license service does not need them. There is no product analytics service. Opening a policy or support link contacts the destination website.

Information from Chrome APIs is used for the resource review and download features described here, in accordance with the Chrome Web Store User Data Policy, including Limited Use. It is never sold or used for advertising, profiling, credit decisions or unrelated purposes. It is not made available for human review unless you deliberately share it for support or disclosure is necessary for security or required by law.

For support, refunds or privacy requests, email [support@veryint.com](mailto:support@veryint.com). Never include a key or receipt link. Our [support guide](https://resources-downloader-pro.phpman1-cloudflare.workers.dev/SUPPORT.md) explains how to report bugs. Keep private URLs, order details and downloaded content out of public reports.

## Policy history

- 30 December 2026. Clarified private receipt access, optional license emails and delivery records.

- 29 December 2026. Separated store and preview versions. Added legal bases, retention criteria, international transfers and privacy rights. Clarified image naming, the publisher’s identity, our new support address and how support email is handled.
- 27 December 2026. Added local language settings in 0.2.0.4 and coverage of the stylesheet URL correction in 0.2.0.3.
- 27 December 2026. Documented optional reload, DevTools listener lifetime, session results and side panel closure in 0.2.0.2.
- 27 December 2026. Added the 0.2.0.1 gallery, panel preference, optional linked-page check, free ZIP comparisons and page blob handling. Clarified DevTools, browser sessions and automatic license checks for the versions above.
- 12 December 2026. The earlier policy described local scans, temporary collection tabs, saved setups, the trial, Stripe checkout and the move from Lemon Squeezy to the license service.
