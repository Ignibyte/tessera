---
number: 46
uuid: 30db293c-367f-4dd1-9010-2eb9f3bad4ee
title: "A write on an insecure origin is never sent, and says nothing"
type: bug
status: open
tags: 
created: 2026-12-18T14:24:26Z
updated: 2026-12-18T14:24:26Z
---

Found by Lotline on 0.4.6, served at http://lotline-rust.desktop/ through Caddy. Every write takes its Tessera-Write-Id from crypto.randomUUID() (src/transport.ts, run), which a browser defines only in a secure context: on plain http with any host but localhost it is undefined. The call throws after the forms listener has prevented the submit (src/forms.ts); run() rejects, the listener catches the rejection and drops it, and nothing is sent, shown or logged. Sign-in, and every other write, does nothing.

Repro: open any page with a POST form on http://<a LAN name>/ (isSecureContext is false) and submit it.

Fix: (1) make the write id from crypto.getRandomValues, which every context has, when randomUUID is not there: a version 4 UUID, as before. (2) A form submission that fails before any request is sent (a failed outcome with no HTTP status, or a rejection) is handed back to the browser, which submits it as it would without Tessera: a write that failed after it was sent stays indeterminate and is never sent again. A kept look: on an origin with no randomUUID, a POST form submits through Tessera with a UUID write id, and a submission Tessera cannot make goes as the browser sends it.
