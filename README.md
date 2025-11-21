# BitMint Protocol

## 🔍 Overview

**BitMint** is a decentralized lending protocol that enables Bitcoin holders to unlock on-chain liquidity without relinquishing custody or exposure. Users can deposit BTC-backed collateral, mint synthetic stablecoins, and access capital in a trust-minimized, overcollateralized fashion—while maintaining full exposure to Bitcoin’s upside.

The protocol leverages **Stacks’ native Bitcoin finality**, offering a seamless bridge between BTC’s security and Clarity’s on-chain logic.

---

## ⚙️ System Overview

BitMint allows users to:

* **Lock BTC collateral** (synthetic representation)
* **Mint synthetic stablecoins** backed by BTC (not implemented in this contract, assumed external)
* **Maintain overcollateralized loan positions**
* **Repay loans and reclaim collateral**
* **Face liquidation if collateral ratio drops below the threshold**

---

## 🧱 Contract Architecture

The BitMint protocol smart contract is written in Clarity and includes the following key components:

### Constants

* **Protocol Owner** (`CONTRACT-OWNER`)
* **Supported Assets**: `BTC`, `STX`
* **Error codes** for all major validation failures

### State Variables

* **Platform Config**

  * `platform-initialized`: gatekeeper for contract operations
  * `minimum-collateral-ratio`: typically ≥ 150%
  * `liquidation-threshold`: typically ≤ 120%
  * `platform-fee-rate`: placeholder for protocol revenue (not yet used)
* **Protocol Metrics**

  * `total-btc-locked`: cumulative BTC collateral
  * `total-loans-issued`: counter for loan IDs

### Data Maps

* `loans`: Loan registry, indexed by loan ID
* `user-loans`: Tracks active loans per user
* `collateral-prices`: BTC price oracle data, set by admin

---

## 🔄 Data Flow

### 1. **Collateral Deposit**

* Users call `deposit-collateral(amount)` to register BTC (synthetic or off-chain escrow assumed).
* Increases `total-btc-locked`.

### 2. **Loan Request**

* User submits a loan request via `request-loan(collateral, loan-amount)`.
* Protocol:

  * Validates collateral ratio using latest BTC price
  * Creates a new loan record in `loans`
  * Updates `user-loans`
  * Increments `total-loans-issued`

### 3. **Repayment**

* Users repay loans with `repay-loan(loan-id, amount)`.
* Protocol calculates accrued interest, validates repayment sufficiency, and marks the loan as repaid.
* Collateral is considered released (assumed off-chain or external contract handles actual asset transfer).

### 4. **Liquidation (Internal Trigger)**

* A private function `check-liquidation` can be called during lifecycle events or externally via a monitor.
* If a loan’s collateral ratio falls below the `liquidation-threshold`, the loan is force-closed, collateral is seized, and loan status becomes `liquidated`.

---

## 🔐 Administrative Controls

Only the protocol owner (`CONTRACT-OWNER`) can:

* Initialize the platform
* Update system parameters (collateral ratio, liquidation threshold)
* Set price feeds for supported assets

All critical actions are protected by access control checks (`tx-sender` validation).

---

## 📖 Public Interface

### 🔍 Read-Only Functions

* `get-loan-details(loan-id)` → Returns loan metadata
* `get-user-loans(user)` → Lists a user’s active loans
* `get-platform-stats()` → Protocol-wide statistics
* `get-valid-assets()` → Supported collateral types

### 🛠️ Public Functions

* `initialize-platform()` → One-time setup
* `update-collateral-ratio(new-ratio)`
* `update-liquidation-threshold(new-threshold)`
* `update-price-feed(asset, new-price)`
* `deposit-collateral(amount)`
* `request-loan(collateral, loan-amount)`
* `repay-loan(loan-id, amount)`

---

## 📐 Architecture Summary

```
             ┌──────────────────────┐
             │  BTC Collateralizer  │
             └─────────┬────────────┘
                       │
                       ▼
             ┌──────────────────────┐
             │  BitMint Protocol    │
             │ (Clarity Smart Contract)
             └──────┬────────┬──────┘
                    │        │
      ┌─────────────┘        └─────────────┐
      ▼                                    ▼
[ Loan Registry ]                 [ Price Oracle Feed ]
      │                                    │
      ▼                                    ▼
[ User Loans Map ]              [ Admin-only Updates ]
```

> **Note:** Actual BTC custody is assumed to be handled by external bridges, custodians, or wrapped BTC protocols on Stacks.

---

## 🔒 Security Considerations

* Collateral ratio and liquidation thresholds are configurable by owner; governance upgrades recommended in future versions.
* Reliance on admin-set price feed—decentralized oracle integration (e.g., Chainlink or Hiro Oracles) is encouraged for production.
* No on-chain transfer of BTC is implemented; assumes trusted integration with off-chain or tokenized BTC mechanisms.

---

## 📌 Future Enhancements

* Synthetic asset minting and redemption module
* Oracle decentralization (e.g., multi-sig or DAO-managed feeds)
* Partial repayments and loan refinancing
* Event emission for better front-end integration
* NFT-based loan positions (for composability)

---

## ✅ Deployment Checklist

* [ ] Ensure off-chain BTC escrow or wrapped BTC mechanism is integrated.
* [ ] Initialize platform via `initialize-platform`.
* [ ] Set price feed using `update-price-feed("BTC", price)`.
* [ ] Configure system parameters.
* [ ] Begin accepting collateral and issuing loans.

---

## 🧾 License

MIT © 2025 BitMint Labs
