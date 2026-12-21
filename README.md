# Amazon Associates Central chat button fix

A Violentmonkey / Tampermonkey userscript that restores the **Start Chatting** button and the **e-mail support form** on Amazon Associates Central when they are broken.

If you are looking for the fix for these symptoms on [affiliate-program.amazon.com/home/contact](https://affiliate-program.amazon.com/home/contact):

- clicking **Start Chatting** does nothing (dead click, no popup, no error),
- **Send E-mail** replaces the page with raw JSON such as `{"valid":false,...,"errors":{"token":"Anti-automation validation failed"}}`,
- opening [affiliate-program.amazon.com/home/contact/chat](https://affiliate-program.amazon.com/home/contact/chat) directly is a blank white page,
- the browser console shows `ReferenceError: regeneratorRuntime is not defined` from Amazon's `TelephonyCustomerDesktopChat` script,

then this userscript is the fix. It is a page-side workaround for an Amazon-side JavaScript bug; nothing on your computer needs changing.

## Symptoms

Observed on 21 December 2026:

- **Start Chatting does nothing.** On the Associates Central contact page (`Contact Associates Customer Service`) the button is visible and clickable, but no chat window opens.
- **The e-mail form returns raw JSON.** Clicking **Send E-mail** submits the form as a plain browser post and replaces the page with a JSON document starting with `"valid": false` and ending with an error such as `"Anti-automation validation failed"` or a token error. No validation messages or verification step appear first.
- **The chat page is blank.** Navigating straight to `https://affiliate-program.amazon.com/home/contact/chat` loads the document title and nothing else.
- **Every browser is affected.** The same failure happens in Chromium, Firefox and Brave, in a brand-new browser profile with no extensions, content blockers, tracking protection or cache — so it is **not** caused by an ad blocker, Brave Shields, Firefox Enhanced Tracking Protection, cookies, or an account-level restriction. (Many "how to fix Amazon Associates chat" guides tell you to disable your content blocker; that will not help here.)
- Amazon.com retail customer-service chat is a different system on amazon.com and is not related to this page.

## Cause

The Associates contact page loads Amazon's `TelephonyCustomerDesktopChat` bundle:

```
https://m.media-amazon.com/images/I/41FglQe2WpL._RC%7C414--LQeMYL.js,41BCbqmB19L.js,513TxwyAz7L.js,D1tqefK155L.js,41pg8WiXyEL.js_.js?AUIClients/TelephonyCustomerDesktopChat
```

(last modified 16 Dec 2026). One module in that bundle (`./src/controller/end-customer-chat-accessor.js`) is compiled Babel async code that calls the global `regeneratorRuntime`, but no script loaded on the page defines it. The bundle therefore throws while it is being loaded:

```
Uncaught ReferenceError: regeneratorRuntime is not defined
    at https://m.media-amazon.com/images/I/41FglQe2WpL._RC%7C414--LQeMYL.js,..._.js?AUIClients/TelephonyCustomerDesktopChat:2170:62
    at ./src/controller/end-customer-chat-accessor.js
```

Because that script throws before it can register itself, the `TelephonyCustomerDesktopChat` module in Amazon's page framework (AmazonUIPageJS) never becomes ready. The contact page's own module, `ac-contact`, waits on it:

```js
e.when("A","a-dropdown","a-button","ac-validator","ac-utils",
       "ac-widget-utils","ac-app-config","TelephonyCustomerDesktopChat")
```

so `ac-contact` never runs and never attaches:

- the `ac-contact-chat-action` click handler for the **Start Chatting** button — the click falls through and nothing happens;
- the `ac-contact-form-submit` click handler and its captcha/anti-automation token flow — the unbound button falls back to a native form POST to `/home/contact/submit`, which the server answers with the JSON error document.

The page at `/home/contact/chat` uses the same broken bundle to render its chat UI, so it stays blank.

### Confirm it in your browser

Open the Associates contact page, press F12 (DevTools) and run in the Console:

```js
typeof window.regeneratorRuntime   // "undefined" when the bug is active
```

Reload the page with the Console open and you will see the `Uncaught ReferenceError: regeneratorRuntime is not defined` line at the top of the load, pointing at the `TelephonyCustomerDesktopChat` URL.

## How the fix works

The userscript defines `globalThis.regeneratorRuntime` at `document-start`, in page context, before any of Amazon's scripts run. The definition is `regenerator-runtime` 0.14.1 (MIT, bundled into the userscript; no network request is made). With the helper present, Amazon's bundle loads normally, `TelephonyCustomerDesktopChat` and `ac-contact` become ready, the click handler binds, and both the chat window and the e-mail form work again.

It does nothing if the page already provides `regeneratorRuntime`, so it can stay installed after Amazon fixes the bundle.

## Install

1. Install a userscript manager in your browser: [Violentmonkey](https://violentmonkey.github.io/) (tested on Firefox) or [Tampermonkey](https://www.tampermonkey.net/).
2. Download [`amazon-associates-chat-fix.user.js`](amazon-associates-chat-fix.user.js).
3. Open the Violentmonkey dashboard (toolbar icon → **Dashboard**, or extension **Preferences**), click **+** → **Install from file…**, choose the downloaded `.user.js` file, and confirm. In Tampermonkey, open the file or paste it into a new script.
4. Reload `https://affiliate-program.amazon.com/home/contact` and log in if needed.

### Scope

The script only runs on Associates Central domains:

- `affiliate-program.amazon.com` (US)
- `affiliate-program.amazon.co.uk`, `amazon.ca`, `amazon.com.au`, `amazon.in`, `amazon.de`, `amazon.fr`, `amazon.it`, `amazon.es`, `amazon.co.jp`

`@grant none` with `@inject-into page` and `@run-at document-start`. It requests no permissions, makes no network requests, and reads/writes no page data.

### Check it works

- On the contact page, **Start Chatting** opens a popup with the chat start form (a greeting with your name and a **Start Chat** button).
- The Console now reports `typeof window.regeneratorRuntime` as `"object"`.

### When Amazon fixes it

The bug is on Amazon's side, so it will go away when they ship a fixed bundle. When that happens, disable or remove the script in Violentmonkey; the script itself refuses to do anything if `regeneratorRuntime` is already defined on the page, so leaving it enabled is harmless.

## Uninstall

Violentmonkey dashboard → the script → **Remove**. Delete the `.user.js` file if you want.

## Notes

- This is an unofficial userscript and is not affiliated with, endorsed by, or supported by Amazon.
- It contains only the polyfill and the description above; no account details, cookies, or personal data.
- If you hit a *different* error in the Console (for example a 403, a login redirect loop, or a different `ReferenceError`), this script will probably not help; open an issue with the console error text so it can be checked.
- First diagnosed 21 December 2026 from the live `affiliate-program.amazon.com/home/contact` and `/home/contact/chat` pages.

## License

MIT. The bundled `regenerator-runtime` 0.14.1 is distributed under the MIT license.
