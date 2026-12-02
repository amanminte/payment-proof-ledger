# PPL Engineering Journal & Roadmap (V1 → V2)

**Project:** Payment Proof & Sales Ledger (PPL)  
**Team:** Amanuel Mintesenot (`CTC-1849-26`) & Nahom Mekuria (`CTC-6077-26`)  
**Last Updated:** December 3, 2026  

---

## 📌 Version 1 (V1) — Completed Foundation (Oct–Nov 2026)

### What We Built
V1 established the core zero-trust payment verification engine (*"never trust the customer's screen; verify exclusively against the merchant's own bank SMS"*):

* **SMS Capture & Webhook:** Token-authenticated `POST /api/sms` endpoint receiving real-time Telebirr (`127`) and CBE SMS messages forwarded from the shop owner's Android phone over local Wi-Fi.
* **Multi-Bank Parsing:** Regex extraction for Telebirr (English & Amharic) and CBE formats, plus automatic OTP/PIN phishing filtering.
* **Matching Engine (Amount + Time Window):** Cashier opens a sale with an amount (`50`, `100`, `200`, `500 ETB` or custom). Incoming bank SMS messages are matched to open pending sales by exact amount within a 10-minute window.
* **Fraud Defenses:**
  * Duplicate replay attack protection (`payments.txn_id` `UNIQUE` constraint + `duplicate_txn` alert).
  * Underpayment detection (`wrong_amount` alert).
  * Staged visual timers (Yellow warning at 2 min, Red `NO PAYMENT` alert at 10 min).
* **Cryptographic Ledger & RBAC:** Sequential SHA-256 hash chain (`verify_chain()`), strict `owner` vs `cashier` role separation, and 10-minute ephemeral accounting passcodes.
* **Verification:** 30 automated `pytest` acceptance & security tests passing, plus live hardware testing with real Telebirr SMS.

### Discovered V1 Limitation
* **Same-Amount Concurrency Collision:** Because V1 matches primarily by **amount**, if multiple customers buy items of the exact same price at the same time (e.g., 10 customers paying `50.00 ETB` simultaneously), amount-only matching cannot reliably tell which customer's SMS belongs to which open sale.

---

## 🚀 Version 2 (V2) — Planned Evolution (QR / Scan-to-Bind & Digital Ethiopia 2030)

### 1. Core Architecture Change: QR / Scan-to-Bind + SMS Cross-Check
Instead of relying solely on the cashier typing an amount and waiting for an amount match, V2 introduces a **QR / Receipt Scan** workflow at the counter:

1. **Customer Pays & Shows Receipt / QR:** Cashier scans the customer's Telebirr/CBE confirmation (QR code or quick screen capture).
2. **Data Extracted from Scan:**
   * **Transaction ID (`Txn ID`)** — unique payment reference
   * **Sender Name** — payer identity for clear counter confirmation
   * **Timestamp (`Time`)** — payment time to enforce freshness
3. **Zero-Trust Cross-Verification (Still Required):**
   * The scanned photo/QR is **never trusted as proof on its own**.
   * PPL uses the extracted `Txn ID` (plus `name`, `amount`, and `time`) as a lookup key and compares it against the **real incoming Bank SMS** received on the shopkeeper's own phone.
4. **Instant 1-to-1 Approval:**
   * Even if **10 customers send the exact same amount at the exact same time**, each sale is uniquely bound to its exact `Txn ID`, eliminating collisions.
   * If the scan happens *before* the SMS arrives, the sale waits in `Pending (Txn ID: ...)` and auto-verifies the moment the matching SMS hits the server.

### 2. Privacy & UX Principles for V2
* **No Raw Photo Hoarding:** Extract `Txn ID`, `name`, and `time` in memory, bind to the sale record, and immediately discard the raw image to save storage and protect customer privacy.
* **Faster for Everyone:** Reduces manual typing for the cashier, speeds up checkout for the customer, and gives the shop owner cleaner audit records.

### 3. Long-Term Platform Goal
* **Standalone Android App:** Consolidate the local Flask server + SMS forwarder + QR/OCR scanner into a single native Android app (Kotlin + Room DB + `RECEIVE_SMS`) so micro-merchants need only one phone — supporting **Digital Ethiopia 2030**.
