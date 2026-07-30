# AES Playground

A single-file, no-build, drop-in-your-browser tool for quickly encrypting and decrypting app payloads during testing. Open [EncrtDecrptPayload.html](EncrtDecrptPayload.html) and go — no server, no install, no dependencies beyond one CDN script.

## Why this exists

Testing flows (Postman, manual QA, debugging a support ticket) often involve payloads that the app encrypts/decrypts with AES before sending over the wire. Instead of spinning up the actual app or writing a throwaway script every time, this tool lets you paste a payload and get a readable result in one click — or go the other way and produce a valid encrypted payload to feed into a request.

## Getting started

1. Open `EncrtDecrptPayload.html` directly in any modern browser (double-click it, or `File > Open`).
2. It needs internet access on first load to pull [`crypto-js@4.0.0`](https://cdnjs.cloudflare.com/ajax/libs/crypto-js/4.0.0/crypto-js.min.js) from a CDN. If you're offline, download that file next to the HTML and update the `<script src>` tag to point at the local copy.

There is no build step, no `npm install`, and nothing to configure — it's a static HTML file.

## Using it

**Decrypt a payload**
1. Paste the encrypted string into the *Payload* box.
2. Press **Decode** (or `Ctrl+Enter`).
3. If the decrypted text is valid JSON, it renders as an interactive tree (expand/collapse, click a key to copy its JSON path, search with `Ctrl+F`). Otherwise it falls back to plain text.

**Encrypt a payload**
1. Paste or type JSON (or plain text) into the *Payload* box.
2. Press **Encode** (or `Ctrl+Shift+Enter`).
3. If the input was valid JSON, it's minified before encryption (smaller, canonical ciphertext) — matching how the app would produce it.

**Other handy bits**
- **Sample** — loads a sample JSON payload so you can try the tool without hunting for a real one.
- **Beautify / Minify** — pretty-print or compact the JSON currently in the input box.
- **↑ Use result** — moves the output back into the input box, so you can round-trip encode → decode or chain edits.
- **📋 Copy / ⬇ Save** — copy the result to clipboard or download it as a file.
- **Tree / Pretty / Raw tabs** — three ways to view a decoded JSON result.
- **Search** — searches keys and values in the result, with match count and next/prev navigation.
- Toggle light/dark theme in the top-right corner (persisted via `localStorage`).

## Secret key

The tool ships with a default key baked in (`usrnsqlgwcgwjjknighuxldm`) so it works out of the box against payloads from the app it was built for. If you need to test against a different key:

1. Type it into the *Secret key* field (click **show** to reveal it while typing).
2. Click **Reset to default** to go back to the built-in key.

The key isn't used as-is — the tool derives the real AES passphrase by stripping the first 2 and last 4 characters (`key.substring(2, key.length - 4)`), matching the derivation logic used by the app itself. The derived value is shown live under the key field so you can sanity-check what's actually being used.

## How it works under the hood

- Encryption/decryption is standard `CryptoJS.AES` (OpenSSL-compatible "passphrase" mode) — the same scheme used by [crypto-js](https://github.com/brix/crypto-js), not a custom cipher.
- Everything runs client-side in the browser. No payload, key, or data is sent anywhere — the only network call is fetching the crypto-js library itself from the CDN.
- All logic lives in one `<script>` block in the HTML file; there's no backend, bundler, or package manifest.

## Limitations / notes

- This is an internal testing convenience tool, not a security product — don't use the default key for anything beyond local/dev testing.
- Requires internet access on first load to fetch crypto-js from the CDN (see setup step above for the offline workaround).
- Clipboard paste/copy features rely on the browser's Clipboard API, which requires a secure context (`https://` or `file://` generally works; some browsers restrict `file://` — use `Ctrl+V` manually if paste doesn't work).
