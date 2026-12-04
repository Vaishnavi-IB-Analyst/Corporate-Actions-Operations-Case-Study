# Corporate Actions Operations: Event Lifecycle & Reconciliation Break Case Study

## Executive Summary
This case study examines the end-to-end operational handling of mandatory corporate actions—specifically a **Cash Dividend** and a **2-for-1 Stock Split**—for an institutional equity position. It walks through key event dates, entitlement computation, custody notifications, and the root-cause resolution of a cash reconciliation break between the internal Portfolio Accounting System and the Sub-Custodian.

---

## 1. Scenario & Position Overview
* **Security:** ABC Global Technologies Ltd. (ISIN: `US0001234567`)
* **Event Type:** Mandatory Cash Dividend ($1.50 per share) + 2-for-1 Stock Split
* **Fund / Client Account:** Apex Institutional Equity Fund
* **Settled Position on Record Date:** 50,000 shares
* **Pending Unsettled Buy Trade (Ex-Date - 1):** 10,000 shares (Settled on Record Date)

---

## 2. Corporate Action Timeline & Critical Dates
| Event Milestone | Date | Operational Action |
| :--- | :--- | :--- |
| **Announcement Date** | 02 Nov 2026 | Scrubbed SWIFT MT564 notification from custodian; validated event terms against Bloomberg. |
| **Ex-Dividend Date** | 12 Nov 2026 | Verified trade cut-offs; flagged 10,000-share buy trade executed on 11 Nov (cum-dividend) for entitlement tracking. |
| **Record Date** | 13 Nov 2026 | Confirmed settled holding of **60,000 shares** (50,000 existing + 10,000 settled buy) eligible for dividend. |
| **Payable Date** | 25 Nov 2026 | Reconciled incoming cash credit ($90,000 gross / $76,500 net after 15% WHT) against expected accrual. |

---

## 3. Entitlement & Withholding Tax (WHT) Calculation
* **Eligible Shares on Record Date:** `60,000 shares`
* **Gross Dividend Entitlement:** `60,000 × $1.50 = $90,000.00`
* **Withholding Tax (15% Treaty Rate):** `$90,000.00 × 15% = $13,500.00`
* **Expected Net Cash Credit:** `$90,000.00 - $13,500.00 = $76,500.00`

---

## 4. Operational Break & Root-Cause Resolution
* **Issue Identified (Payable Date + 1):** Sub-custodian credited **$63,750.00** (calculated on 50,000 shares) instead of **$76,500.00**, creating a **$12,750.00 cash break**.
* **Root Cause:** The 10,000-share buy trade settled late on Record Date afternoon after the custodian's initial entitlement snapshot, resulting in a market claim requirement against the selling counterparty.
* **Resolution Steps:**
  1. Raised an immediate cash break ticket in the reconciliation tracker and matched trade settlement timestamps (SWIFT MT545).
  2. Issued a **Market Claim (SWIFT MT564/MT568)** via the custodian to the delivering broker for the 10,000-share dividend entitlement (`$12,750.00` net).
  3. Tracked claim settlement on `Payable Date + 3`, posted the compensating cash entry, and closed the break with zero P&L impact.

---

## 5. Controls & Key Takeaways
* **Ex-Date Trade Scrubbing:** Mandatory T+0 audit of trades executed around Ex-Date/Record Date to catch late-settling positions early.
* **Three-Way Reconciliation:** Automated daily matching across Internal OMS, Fund Accounting, and Custodian SWIFT MT566/MT950 statements.
* **Tools & Standards:** SWIFT Messaging (`MT564`, `MT566`, `MT568`, `MT545`), Excel Entitlement & Break Tracker, Tax Treaty Validation.
