---
title: "MSG & EML Email Viewer — Privacy Policy"
date: 2026-07-02
url: "/msg-eml-viewer/privacy/"
description: "Privacy policy of the MSG & EML Email Viewer browser extension: emails are parsed locally, with no data collection and no analytics."
images: ["/msg-eml-viewer/viewer.png"]
build:
  list: never
showtoc: true
tocopen: true
ShowReadingTime: false
ShowWordCount: false
ShowShareButtons: false
ShowBreadCrumbs: false
hidemeta: true
---

_Last updated: 30 December 2026_

> **TL;DR** — Everything happens locally in your browser. The extension does
> **not** collect, transmit, sell, or share any data. No analytics, no tracking,
> no servers operated by the developer.

## What the extension does

**MSG & EML Email Viewer** intercepts `.msg` and `.eml` email file downloads
from sites you configure and opens them in a built-in viewer instead of saving
them to disk. To do this, it:

- Reads the download URL and, when needed, re-fetches the file using your
  existing browser session so it can be parsed.
- Reads a file from your computer only when you pick it with **"Open local
  file"** or in the viewer, or drop it onto the viewer. The extension cannot
  browse your disk, and the file is not uploaded anywhere.
- Parses the email (subject, sender, recipients, date, body, attachments)
  **entirely on your device**.
- Stores your preferences (URL patterns, on/off toggles, theme) on this device
  using the browser's `storage.local` API (from version 1.0.3; earlier versions
  use the browser's sync storage, see
  [Data retention & deletion](#data-retention--deletion)). The "load remote images" choice
  applies only to the email you are viewing and is not stored.

## Data we collect

**None.**

| | |
| --- | --- |
| Data collection | ❌ None |
| Data sent to the developer | ❌ Never |
| Third-party sharing or sale | ❌ Never |
| Advertising / tracking | ❌ None |
| Analytics | ❌ None |

The extension never uploads email contents, attachments, or settings. The only
network requests it makes are downloading the file you open from its original
address and, if you allow it for an email, loading that email's remote images.

## Permissions

| Permission | Why it is needed |
| --- | --- |
| `downloads` | Detect and cancel `.msg`/`.eml` downloads so they open in the viewer instead of being saved. |
| `storage` | Save your preferences locally on your device. |
| `contextMenus` | Add a right-click **"Open with MSG & EML Viewer"** item on links. |
| `host_permissions` (`<all_urls>`) | Fetch the original file from any origin — including authenticated corporate intranets — using your session, so it can be parsed locally. No page content is read or sent anywhere. |

## Remote content

Remote images inside emails are **blocked by default** to prevent tracking
pixels. You may opt in per email to load them; your browser then requests those
images directly from their host, exactly as any web page would.

Images embedded in the email file itself are shown without any network request.

## Data retention & deletion

The only data stored is your local preferences. Removing the extension deletes
all locally stored settings.

Versions up to 1.0.2 kept preferences in the browser's sync storage, which your
browser may have synchronized through your browser account. Newer versions copy
them to local storage once and no longer write to sync storage. The old synced
copy is not deleted automatically.

## Limited Use

The use of information received from Google APIs will adhere to the
[Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq),
including the Limited Use requirements.

## Contact

Questions about this policy? Reach out via [eth0.pp.ua](https://eth0.pp.ua/) or
on [GitHub](https://github.com/Evgeniyme).

## Changes

This policy may be updated over time; the _"Last updated"_ date above always
reflects the current version.
