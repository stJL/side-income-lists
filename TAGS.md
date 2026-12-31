# Tag Legend & Taxonomy

This repository uses a four-facet tagging system designed for quick scanning on GitHub, structured filtering on a future web directory, and clean indexing for search engines and AI search.

---

## 1. Core Tags (Used in `README.md` Tables)

Each row in `README.md` displays **3–6 core tags** covering what device runs it, how it works, what it pays, and any regional/status notes.

### Environment & Device
* **Desktop & Server:**
  * `desktop` — Shorthand when **Windows, macOS, and Linux** are all supported (full OS breakdown stored in inline comments or `platforms/<slug>.md`).
  * `windows` `macos` `linux` `raspberry-pi` — Used individually when only specific desktop/ARM platforms are supported.
  * `docker` — Official or supported containerized deployment (VPS, NAS, home server).
* **Mobile:** `android` `ios`
* **Browser:**
  * `extension` — Browser extension (Chrome / Edge / Chromium / Firefox).
  * `web` — Pure web browser app or website (no dedicated install required).

### Mechanics & Niche
* **Nodes & Network:** `bandwidth` `depin` `node` `compute`
* **Mobile & Daily Loops:** `sms` `video` `surveys` `receipts` `search` `check-in`
* **Micro-earning & Ads:** `faucet` `ptc` `offerwalls` `ads`
* **Commerce, Travel & Finance:** `cashback` `esim` `travel` `wallet` `exchange` `banking`

### Payout & Rewards
* `crypto` — Cryptocurrency or on-chain tokens
* `paypal` — PayPal cash payouts
* `gift-cards` — Digital gift cards / vouchers
* `fiat` — Bank transfer, e-wallet balance, or direct local-currency cashback
* `points` — Pre-TGE points or redeemable platform credits
* `mobile-data` — Free eSIM / mobile data allowances

### Region & Status
* `🇲🇾 Malaysia-only` — Primarily restricted to Malaysia (`malaysia-only`)
* `🧪 testing` — Currently testing payout reliability (`testing`)
* `⏸️ paused` — Currently paused or inactive (`paused`)
* `campaign` — Time-limited campaign referral link (`campaign`)

---

## 2. Risk & Friction Tags (Reserved for `platforms/<slug>.md`)

To keep `README.md` compact, eligibility and friction tags live in each platform page's YAML frontmatter (`requirements: [...]`) for advanced filtering:

* `kyc` — Identity verification required to use or withdraw.
* `apk-sideload` — Distributed via APK download outside official app stores.
* `spare-device` — Requires elevated permissions (e.g., Accessibility service) or carries higher risk; spare device recommended.
* `spend-required` — Requires deposit, purchase, trading volume, or loan drawdown to unlock rewards/cashback.

---

## 3. Machine-Readable & Future Website Mapping

* **Emoji Normalization:** Programmatic parsers strip leading emojis and spaces to derive lowercase `kebab-case` filter keys:
  * `🇲🇾 Malaysia-only` → `malaysia-only`
  * `🧪 testing` → `testing`
  * `⏸️ paused` → `paused`
* **Inline Compatibility Notes:** Until individual `platforms/<slug>.md` pages are populated, `README.md` may contain single-line HTML comments (`<!-- os: windows, macos, linux -->`) inside table cells to preserve exact OS compatibility without overflowing table width.
