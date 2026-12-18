---
number: 46
uuid: 30db293c-367f-4dd1-9010-2eb9f3bad4ee
title: "A write on an insecure origin is never sent, and says nothing"
type: bug
status: done
tags: 
created: 2026-12-18T14:24:26Z
updated: 2026-12-18T17:23:52Z
phase: "check"
closed: 2026-12-18T17:23:52Z
---

Found by Lotline on 0.4.6, served at http://lotline-rust.desktop/ through Caddy. Every write takes its Tessera-Write-Id from crypto.randomUUID() (src/transport.ts, run), which a browser defines only in a secure context: on plain http with any host but localhost it is undefined. The call throws after the forms listener has prevented the submit (src/forms.ts); run() rejects, the listener catches the rejection and drops it, and nothing is sent, shown or logged. Sign-in, and every other write, does nothing.

Repro: open any page with a POST form on http://<a LAN name>/ (isSecureContext is false) and submit it.

Fix: (1) make the write id from crypto.getRandomValues, which every context has, when randomUUID is not there: a version 4 UUID, as before. (2) A form submission that fails before any request is sent (a failed outcome with no HTTP status, or a rejection) is handed back to the browser, which submits it as it would without Tessera: a write that failed after it was sent stays indeterminate and is never sent again. A kept look: on an origin with no randomUUID, a POST form submits through Tessera with a UUID write id, and a submission Tessera cannot make goes as the browser sends it.

## Comments

### 2026-12-18T17:19:40Z

Plan. src/transport.ts: the write id comes from crypto.randomUUID when the context has it, else from crypto.getRandomValues as a version 4 UUID; an error thrown while run() makes it is reported and answered failed, as run()'s other refusals are. src/forms.ts: a submission that fails before it is sent is handed back: the form is marked, requestSubmit(submitter) runs again, and the listener leaves the marked submit to the browser. The mark lasts only for that call, so a later submit is Tessera's again.

The check the brief asked for, "a write that was sent and failed is indeterminate, never failed": it holds for the write's own answer (dispatch answers indeterminate for a network failure, and run()'s catch does for anything thrown; interpret's failed outcomes carry httpStatus). It does not hold in two cases. (1) A write answered with Tessera-Location returns the outcome of the visit that follows, and that visit can be failed with no httpStatus (an interceptor that throws on it, say). (2) An interceptor's after or error that throws rejects the submission after the write was sent. Handing either back would send the write twice. So src/forms.ts also records, through the transport's own before hook, which form's write was dispatched, and never hands that one back. A read may go again. An interceptor's before that throws on a write stays indeterminate, as now, so it is not handed back.

Tests. Unit (transport.test.ts): without randomUUID, ids are v4 and two differ; a crypto that throws gives failed, reported, nothing sent. Unit (forms.test.ts): handed back once with its submitter, for a failed outcome and for a rejection; the next submit is Tessera's; a GET form too; not handed back after a network failure, a failed follow-up visit or a throwing after. Browser (forms.spec.ts, Chromium and Firefox), on /form with its POST held by the controller and answered by the server's own /form: with Crypto.prototype.randomUUID removed it lands without a reload and the server saw a UUID; with data-target="@nowhere" the server gets the browser's own request. Bite: revert src/transport.ts, then src/forms.ts, alone.

Docs: protocol.md 4.5 and 5.8, decisions.md (decided by Chad, 2026-12-18), CHANGELOG.

### 2026-12-18T17:23:35Z

Check: npm run check passed (837 unit and property tests; default build 34,127 bytes gzipped, csp 41,987, budgets unchanged). npm run test:browser passed, 286 of 286 (Chromium and Firefox). npm run test:browser:webkit passed, 143 of 143. Each was judged by its exit code.

Firefox did not start here at first: this host (Ubuntu 26.04) lacks libgtk-3-0t64 and libxcursor1. Nothing was installed. Those packages and two they need (libcolord2, libxinerama1) were downloaded from the Ubuntu archive with apt-get download, unpacked in a scratch directory, and named in LD_LIBRARY_PATH for the test:browser run. The next session here needs them too, or sudo npx playwright install-deps firefox.

Bite: with src/transport.ts from main, the 2 new transport unit tests and the UUID browser test fail in both engines. With src/forms.ts from main, 4 of the new form unit tests and the hand-back browser test fail in both engines. Without the dispatched check in src/forms.ts, the 2 tests for a write already sent (a failed follow-up visit, a throwing after) fail.

One change from the plan: the form is handed back in a task of its own. The browser test showed that a click's submission can fail in a microtask while its submit event is still being dispatched, when a browser ignores requestSubmit; jsdom did not show it.

### 2026-12-18T17:23:52Z

Delivered via PR #60 (9c731bf). Writes are sent from an insecure origin, and a form submission that fails before it is sent goes to the browser.
