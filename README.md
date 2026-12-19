# لوحة عمر ٢ — مراقبة تطبيقات رويدنت

A single static page, no server and no paid service. It reads one encrypted
data file and renders, per app: installs, ad revenue, Apple sales, screenshot
counts against the targets (8 on Play, 10 plus 2 on Apple), in-app products,
AdMob units and the problems with severity, owner and delivery state.

**The data is encrypted.** `data/board.enc.json` is AES-GCM, the key is derived
(PBKDF2-SHA256, 250k) from a passcode typed in the browser. Nothing secret is in
this repository, and the passcode is never stored here or in the page.

## Where the data comes from
`RoidNet-Ai/ykstytdeneme` → `.github/workflows/omar2_board.yml` (read-only).
It reads Google Play, App Store Connect, AdMob and RevenueCat with the existing
CI secrets, encrypts the payload, and keeps it as a 1-day artifact. The owner's
side decrypts it and publishes `data/board.enc.json` here.

## Rules
- Read-only. Nothing here changes a store, a product, a price or an app.
- No secrets, no keys, no plaintext revenue in this repository.
- Every number carries its source and period. Missing data is shown as
  unavailable with the reason, never as zero.

## His decisions
A comment and a dismissal are stored in the browser (localStorage). A dismissed
item is excluded from the open counts and from what goes to Musa or Omar 1.
