---
title: "MSG & EML Email Viewer: open email files right in the browser"
date: 2026-12-30
description: "A browser extension for Chrome and Firefox that opens .msg and .eml files in a built-in viewer, without uploading them anywhere."
summary: "A browser extension for Chrome and Firefox that opens .msg and .eml files in a built-in viewer, without uploading them anywhere."
---

People attach emails to Jira and ServiceDesk tickets as `.msg` or `.eml` files.
To read one, you download it, look for an app that can open it, and end up with
one more file in your Downloads folder.

I made a browser extension that skips all of that. Click the attachment, and the
email opens in a new tab.

![An email opened in the viewer](/msg-eml-viewer/viewer.png)

## What it does

- Opens Outlook `.msg` and standard `.eml` files, with their attachments.
- Works automatically on the sites you choose. Jira is on the list by default.
- Opens any other link to an email file from the right-click menu.
- Prints an email or saves it as a PDF.
- Has light and dark themes.

## Your emails stay with you

Files are parsed in your browser and are not uploaded anywhere. There is no
server behind the extension and no analytics. Remote images are blocked until
you allow them, so tracking pixels don't load when you open an email.

The details are in the [Privacy Policy](/msg-eml-viewer/privacy/).

## New in 1.0.3

- Images embedded in an email are shown in place.
- An **Open local file** button opens emails already saved on your computer.
- Potentially dangerous attachments are clearly marked.

New versions are reviewed by the stores first, so 1.0.3 may reach them a little
later than this post.

## Try it

- [Get it on the Chrome Web Store](https://chromewebstore.google.com/detail/msg-eml-email-viewer/egkhffpepjgikgehkpaoblhjdkdmnbdo)
- [Get it on Firefox Add-ons](https://addons.mozilla.org/firefox/addon/msg-eml-email-viewer/)
- [Read the user guide](/msg-eml-viewer/)

It's free. If it saves you some time, you can
[buy me a coffee](https://buymeacoffee.com/thegeka) or leave a rating in either
store.
