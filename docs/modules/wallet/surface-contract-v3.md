# WALLET SURFACE CONTRACT v3.0

**Module:** Wallet (All 6 Screens)
**Version:** v3.0
**Generated:** 2026-04-06
**Primary OS:** Payment & Settlement OS v2.1 LOCKED
**Secondary OSes:** Compensation OS v1.9 LOCKED, Asset Custody OS v1.5 LOCKED
**Tertiary OS:** Exit OS v1.7 LOCKED
**Removed:** Enforcement & FPV OS (all freeze signals route through Compensation posture — INV-PAY-11)
**Constitution:** v2.1 §3 (permissions) + §13 (no business logic in app)
**Rule:** This contract is the ONLY document both backend and UX build against.

**v2.0 → v3.0 changes:**
- Primary OS: v2.0.1 → v2.1
- Bank account entity added: 3 new endpoints (GET/POST/DELETE /wallet/bank-account)
- Withdrawal gate: active bank account required (INV-PS-23). New blocked reason: NO_BANK_ACCOUNT
- Wallet ledger entry types: 8 → 10 canonical authoritative enum. INTERVENTION_SUPPORT → INTERVENTION_CREDIT. Added: SETTLEMENT_CORRECTION, WITHDRAWAL.
- Deposit ledger entry types: DEPOSIT_FORFEITURE added (resolves PC-01 from v2.0)
- PC-02 carried forward (wallet entry type names — build spec must confirm)
- Bank account invariants: INV-SC-61 through INV-SC-68
- Bank account behavioral assertion added

---

# SECTION 1 — RESPONSE JSON

---

## 1.1 GET /wallet — Wallet Home

Decision surface: "Can I withdraw? How much? When?"

```jsonc
// GET /wallet
// Auth: Owner OR Admin (both can view — Constitution §3)
{
  // === Balances (Payment OS v2.1 §4.4) ===
  // GET responses: display-formatted strings. Server owns formatting. [Constitution §13 Rule 1]
  "walletBalance": "₹18,450",          // WALLET_BALANCE. Total ledger balance. [PS §4.4]
  "reservedForSettlement": "₹3,200",   // RESERVED_FOR_SETTLEMENT. Earmarked amount. [PS §4.4]
  "availableBalance": "₹15,250",       // AVAILABLE_BALANCE = walletBalance - reservedForSettlement. Derived. [PS §4.4]
  "pendingLiability": "₹800",          // Total outstanding liability. Types: carry fee overflow, damage/loss excess, FPV debit overflow. [PS §5.2]

  // === Wallet State (Payment OS v2.1 §4.1) ===
  "walletState": "ACTIVE",
  // enum: "ACTIVE" | "HOLD" | "FROZEN" | "SETTLING" | "CLOSED"
  // [PS §4.1] — exclusively follows Compensation posture (COMP_POSTURE_CHANGED). [INV-PAY-11]

  "walletStateReason": null,
  // nullable. Populated when walletState != ACTIVE. Uses exact OS trigger terms.
  // Values: "FINANCIAL_HOLD" (HOLD) | "PAYOUT_FROZEN" (FROZEN) | "EXIT_TRIGGERED" (SETTLING) | "EXIT_COMPLETED" (CLOSED)
  // Sources: HOLD/FROZEN → Compensation OS §3 posture terms. SETTLING/CLOSED → Exit OS lifecycle terms.

  // === Settlement (Payment OS v2.1 §4.4, §5.1) ===
  "settlement": {
    "cadence": "TWICE_WEEKLY",          // [PS §5.1] — system-defined, non-configurable
    "nextSettlementDate": "2026-04-07T23:00:00+05:30",  // ISO 8601. P193 (settlement days), P194 (batch time, Asia/Kolkata). [PS §5.1]
    "lastSettlement": {
      "amount": "₹12,400",             // display-formatted. [PS Appendix A Level 1]
      "date": "2026-04-03T23:00:00+05:30",
      "status": "COMPLETED"             // enum: "COMPLETED" | "PROCESSING" | "FAILED"
    },
    "reserveMode": "PROVISIONAL",       // enum: "PROVISIONAL" | "STRICT". v1 = PROVISIONAL only. [PS §4.4]
    "reserveBadge": "PROVISIONAL"        // display. enum: "PROVISIONAL" | "STRICT". [PS v2.1 §4.4 — "Strict" per P_SETTLEMENT_RESERVE_MODE]
  },

  // === Withdrawal Eligibility (Payment OS v2.1 §4, §4.5, §4.8) ===
  "withdrawalEligibility": {
    "canWithdraw": true,                // derived gate: walletState=ACTIVE AND hasBankAccount AND isWithdrawalDay AND availableBalance>0 AND remainingToday>0 AND isOwner
    "hasBankAccount": true,             // true if exactly 1 ACTIVE bank account exists. [PS v2.1 §4.8, INV-PS-23]
    "isWithdrawalDay": true,            // today ∈ P175 (P_PA_WITHDRAWAL_DAYS). [PS §4]
    "nextWithdrawalDay": null,          // ISO date. null if today is withdrawal day. Populated otherwise. [PS §4 CSP visibility]
    "withdrawalsToday": 0,              // count of withdrawals completed/failed today. [PS §4 P176]
    "maxWithdrawalsPerDay": 1,          // P176 (P_PA_MAX_WITHDRAWALS_PER_DAY). Default=1 [PS v2.1 TRD-PAY-08]
    "remainingToday": 1,                // maxWithdrawalsPerDay - withdrawalsToday. Derived.
    "minimumWithdrawal": "₹0",         // display-formatted. Rs.0 — any positive balance withdrawable. [PS §5.1]
    "blockedReason": null               // nullable. Populated when canWithdraw=false. Reports first failing gate per canonical priority order.
    // enum: "NOT_OWNER" | "WALLET_STATE_NOT_ACTIVE" | "NO_BANK_ACCOUNT" | "NOT_WITHDRAWAL_DAY" | "INSUFFICIENT_BALANCE" | "DAILY_LIMIT_REACHED" | "SETTLEMENT_PROCESSING"
    // [PS §4 + §4.5 step 1 + §4.8 INV-PS-23 + Constitution §3]
    // Priority (canonical — matches POST /wallet/withdraw gate order):
    // NOT_OWNER > WALLET_STATE_NOT_ACTIVE > NO_BANK_ACCOUNT > NOT_WITHDRAWAL_DAY > INSUFFICIENT_BALANCE > DAILY_LIMIT_REACHED > SETTLEMENT_PROCESSING
    // Rationale: permission first (security), then system state, then eligibility. Same order for GET display and POST rejection.
  },

  // === Bank Account Summary (Payment OS v2.1 §4.8) ===
  "bankAccount": {
    "exists": true,                     // true if CSP has at least one bank account (ACTIVE or INACTIVE)
    "activeBankName": "HDFC Bank",      // nullable. Display name of ACTIVE bank. null if no ACTIVE account. [PS v2.1 §4.8]
    "activeAccountLastFour": "4321",    // nullable. Last 4 digits of ACTIVE account. null if no ACTIVE account. [PS v2.1 §4.8]
    "state": "ACTIVE"                   // nullable. enum: "ACTIVE" | "INACTIVE" | null (no account). [PS v2.1 §4.8]
  },

  // === Permission Context (Constitution §3) ===
  "permissions": {
    "canWithdraw": true,                // true only for Owner. Admin = false. [Constitution §3]
    "canTransferToDeposit": true,       // true for Owner + Admin. [Constitution §3: Admin can add money]
    "canManageBankAccount": true,       // true only for Owner. Admin = false. [Constitution §3 + PS v2.1 §4.8 INV-PS-24]
    "role": "OWNER"                     // enum: "OWNER" | "ADMIN". [Constitution §3]
  }
}
```

---

## 1.2 GET /wallet/earnings — Earnings & Transaction History

```jsonc
// GET /wallet/earnings?cycle=current | GET /wallet/earnings?from=2026-03-01&to=2026-03-31
// Auth: Owner OR Admin (both can view — Constitution §3)
// No entryType filter in v1. Grouped by cycle. (DQ-04: founder decision)
{
  "cycle": {
    "id": "SC-2026-W14-A",
    "startDate": "2026-04-01",
    "endDate": "2026-04-03",
    "status": "LOCKED",                 // enum: "OPEN" | "LOCKED" | "SETTLED"
    // OPEN = accumulating. LOCKED = SETTLEMENT_LOCKED fired (atomic). SETTLED = disbursed. [PS §4.4]
    "postureVerificationStatus": "VERIFIED"  // enum: "VERIFIED" | "UNVERIFIED". [CS §3 POSTURE_UNVERIFIED]
  },

  "summary": {
    "totalCredits": "₹15,600",         // display-formatted.
    "totalDebits": "₹3,200",           // display-formatted.
    "netAmount": "₹12,400"             // display-formatted.
  },

  "entries": [
    {
      "entryId": "ENT-20260402-0001",
      "entryType": "BASE_PAYOUT",
      // enum (credits): "BASE_PAYOUT" | "BONUS_CREDIT" | "FPV_RELEASED" | "INTERVENTION_CREDIT" | "SETTLEMENT_CORRECTION"
      // enum (debits): "CARRY_FEE" | "NETBOX_SECURITY_DEDUCTION" | "FPV_DEDUCTION" | "LIABILITY_AUTO_ADJUST" | "SETTLEMENT_CORRECTION" | "WITHDRAWAL"
      // [PS v2.1 §4.4 Wallet Ledger Entry Types — canonical authoritative 10-type enum]
      // Note: SETTLEMENT_CORRECTION can be credit or debit. Direction field disambiguates.
      // Note: INTERVENTION_CREDIT (not INTERVENTION_SUPPORT) per PS v2.1 §4.4 authoritative enum.
      "amount": "₹300",                // display-formatted. C01 = ₹300 per recharge. [CS §4 C01]
      "direction": "CREDIT",            // enum: "CREDIT" | "DEBIT"
      "timestamp": "2026-04-02T14:30:00+05:30",
      "sourceRef": "RCHG-20260402-042",
      "description": null,              // nullable. Server-sent display string for special entries.
      "connectionId": "CONN-1042",      // nullable. Present for BASE_PAYOUT, BONUS_CREDIT only.
      "netboxId": null,                 // nullable. Present for CARRY_FEE, NETBOX_SECURITY_DEDUCTION only.
      "cycleId": "SC-2026-W14-A",
      "correctionRef": null             // nullable. Present for SETTLEMENT_CORRECTION only. Links to original entry. [PS v2.1 §4.4]
    },
    {
      "entryId": "ENT-20260402-0087",
      "entryType": "CARRY_FEE",
      "amount": "₹50",
      "direction": "DEBIT",
      "timestamp": "2026-04-02T23:00:00+05:30",
      "sourceRef": "NB-0034",
      "description": null,
      "connectionId": null,
      "netboxId": "NB-0034",
      "cycleId": "SC-2026-W14-A",
      "correctionRef": null
    },
    {
      "entryId": "ENT-20260403-0012",
      "entryType": "SETTLEMENT_CORRECTION",
      "amount": "₹200",
      "direction": "CREDIT",
      "timestamp": "2026-04-03T10:00:00+05:30",
      "sourceRef": "CORR-20260403-001",
      "description": "Settlement correction — forward-effective",  // server-sent for correction entries
      "connectionId": null,
      "netboxId": null,
      "cycleId": "SC-2026-W14-A",
      "correctionRef": "ENT-20260401-0042"  // references original entry being corrected
    }
  ],

  "pagination": {
    "totalEntries": 142,
    "page": 1,
    "pageSize": 50,
    "hasMore": true
  }
}
```

---

## 1.3 GET /wallet/deposit — Security Deposit

```jsonc
// GET /wallet/deposit
// Auth: Owner OR Admin (both can view — Constitution §3)
{
  "balance": "₹18,000",               // display-formatted. current_ledger_balance. [PS §7.2]
  "creditedBalance": "₹20,000",       // display-formatted. Total credits historically. [PS §7.2 payload]
  "claimedBalance": "₹2,000",         // display-formatted. Total debits (claims) historically. [PS §7.2 payload]
  "devicesIssued": 78,
  "devicesReturned": 3,
  "devicesPending": 0,

  // === Transfer eligibility (Payment OS v2.1 §4.6) ===
  "canTransferFromWallet": true,       // walletState=ACTIVE AND role=OWNER|ADMIN AND amount<=AVAILABLE_BALANCE. [PS §4.6 + INV-PS-20 + Constitution §3]
  "transferBlockedReason": null,       // nullable. enum: "WALLET_STATE_NOT_ACTIVE" | null
  // [PS §4.6: transfer blocked in HOLD, FROZEN, SETTLING, CLOSED states]

  "entries": [
    {
      "entryId": "DEP-20260101-001",
      "entryType": "INITIAL_DEPOSIT",
      // enum: "INITIAL_DEPOSIT" | "DEVICE_ISSUED" | "DEVICE_RETURN_CREDIT" | "DAMAGE_CLAIM" | "LOSS_RECOVERY" | "SECURITY_PAID" | "SECURITY_FROM_WALLET" | "DEPOSIT_FORFEITURE" | "SETTLEMENT_RELEASE"
      // [PS v2.1 §7.2 — 9 deposit entry types]
      // DEPOSIT_FORFEITURE: triggered by ASSET_LIABILITY_SETTLED (device write-off). Deposit applied toward write-off liability. [PS v2.1 §7.2]
      "amount": "₹20,000",            // display-formatted. [PS §7.2]
      "direction": "CREDIT",           // enum: "CREDIT" | "DEBIT"
      "timestamp": "2026-01-15T10:00:00+05:30",
      "netboxId": null,                // nullable. Present for DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY, DEPOSIT_FORFEITURE.
      "conditionRef": null,            // nullable. Present for DAMAGE_CLAIM, LOSS_RECOVERY, DEPOSIT_FORFEITURE only. [PS §7.2 payload]
      "runningBalance": "₹20,000",     // display-formatted. Balance after this entry.
      "correctionRef": null            // nullable. References correction if adjustment. [PS §7.2 payload]
    }
  ],

  "pagination": {
    "totalEntries": 82,
    "page": 1,
    "pageSize": 50,
    "hasMore": true
  }
}
```

---

## 1.4 POST /wallet/withdraw — Initiate Withdrawal

Owner-only. Atomic debit-execute-or-rollback. No intermediate state. [ASM-PAY-06]

### Request

```jsonc
// POST /wallet/withdraw
// Auth: Owner ONLY (Constitution §3: Admin cannot take money OUT)
{
  "amount": 1525000                     // paise (int64). POST requests use paise. Must be > 0 and <= availableBalance. [PS §4.5]
}
```

### Validation Rules (all server-enforced)

| Gate | Rule | Source | Failure code |
|------|------|--------|-------------|
| Permission | role = OWNER | Constitution §3 | `NOT_OWNER` |
| Wallet state | walletState = ACTIVE | PS §4.1, §4 Withdrawal Window | `WALLET_STATE_NOT_ACTIVE` |
| Bank account | active bank account exists | PS v2.1 §4.5 step 1, §4.8 INV-PS-23 | `NO_BANK_ACCOUNT` |
| Withdrawal day | today ∈ P175 | PS §4 (P175) | `NOT_WITHDRAWAL_DAY` |
| Balance | amount <= AVAILABLE_BALANCE | PS §4.4, §4.5 | `INSUFFICIENT_BALANCE` |
| Daily cap | withdrawalsToday < P176 | PS §4 (P176, default=1) | `DAILY_LIMIT_REACHED` |
| Amount positive | amount > 0 | PS §5.1 | `INVALID_AMOUNT` |
| Settlement not processing | settlement batch complete for this CSP | PS v2.1 §4.4, FM-PAY-08 | `SETTLEMENT_PROCESSING` |
| Mutation priority | no higher-priority debit claim pending | PS v2.1 §4.4 priority order | `HIGHER_PRIORITY_PENDING` |

### Success Response (200)

```jsonc
// Atomic: bank confirmed in same transaction. Wallet debited. [ASM-PAY-06]
{
  "withdrawalId": "WD-20260405-002",
  "amount": "₹15,250",                 // display-formatted (success is a read-like response)
  "status": "COMPLETED",               // Only terminal outcome on success. [PS v2.1 §4.5]
  "completedAt": "2026-04-05T11:00:05+05:30",
  "walletBalanceAfter": "₹3,200",      // display-formatted. [PS §4.5 WITHDRAWAL_COMPLETED payload]
  "remainingWithdrawalsToday": 0
}
```

### Failure Response (422)

```jsonc
{
  "error": "WITHDRAWAL_REJECTED",
  "reason": "NOT_WITHDRAWAL_DAY",
  // enum: "NOT_OWNER" | "WALLET_STATE_NOT_ACTIVE" | "NO_BANK_ACCOUNT" | "NOT_WITHDRAWAL_DAY" | "INSUFFICIENT_BALANCE" | "DAILY_LIMIT_REACHED" | "INVALID_AMOUNT" | "SETTLEMENT_PROCESSING" | "HIGHER_PRIORITY_PENDING" | "BANKING_FAILURE"
  // NO_BANK_ACCOUNT: no ACTIVE bank account. CSP must add one first. [PS v2.1 §4.5 step 1, §4.8 INV-PS-23]
  // BANKING_FAILURE: bank rejected within atomic transaction. Wallet unchanged. [PS v2.1 §4.5]
  "nextWithdrawalDay": "2026-04-07",    // nullable. Present when reason = NOT_WITHDRAWAL_DAY.
  "availableBalance": 1525000           // paise (int64). Error responses use paise for computation context.
}
```

---

## 1.5 GET /wallet/withdrawals — Withdrawal History

```jsonc
// GET /wallet/withdrawals
// Auth: Owner OR Admin (both can view — Constitution §3)
{
  "withdrawals": [
    {
      "withdrawalId": "WD-20260405-001",
      "amount": "₹5,000",              // display-formatted
      "status": "COMPLETED",
      // enum: "COMPLETED" | "FAILED"
      // [PS v2.1 §4.5 — two terminal outcomes only. No INITIATED.]
      "completedAt": "2026-04-05T10:30:05+05:30",  // non-null when COMPLETED
      "failedAt": null,                 // non-null when FAILED
      "failureReason": null,            // non-null when FAILED. enum: "BANKING_FAILURE"
      // [PS v2.1 §4.5: "bank rejected or unavailable" — single failure cause in atomic model]
      "walletBalanceAfter": "₹13,450",  // display-formatted. [PS §4.5 payload]
      "bankName": "HDFC Bank",          // display. Bank used for this withdrawal. [PS v2.1 §4.8]
      "accountLastFour": "4321"         // display. Last 4 digits. [PS v2.1 §4.8]
    },
    {
      "withdrawalId": "WD-20260401-003",
      "amount": "₹8,000",
      "status": "FAILED",
      "completedAt": null,
      "failedAt": "2026-04-01T09:00:02+05:30",
      "failureReason": "BANKING_FAILURE",
      "walletBalanceAfter": "₹16,200",  // display-formatted. Wallet unchanged on FAILED.
      "bankName": "HDFC Bank",
      "accountLastFour": "4321"
    }
  ],

  "pagination": {
    "totalEntries": 24,
    "page": 1,
    "pageSize": 20,
    "hasMore": true
  }
}
```

---

## 1.6 POST /wallet/deposit/transfer — Add Money to Deposit (Cross-Ledger)

Owner or Admin. Atomic wallet-to-deposit transfer.

### Request

```jsonc
// POST /wallet/deposit/transfer
// Auth: Owner OR Admin (Constitution §3: Admin can add money IN)
{
  "amount": 200000                      // paise (int64). POST requests use paise. Must be > 0. Must not exceed AVAILABLE_BALANCE. [PS §4.6 + INV-PS-20]
}
```

### Validation Rules

| Gate | Rule | Source | Failure code |
|------|------|--------|-------------|
| Permission | role = OWNER or ADMIN | Constitution §3 | `NOT_AUTHORIZED` |
| Wallet state | walletState = ACTIVE | PS §4.6, INV-PS-20 | `WALLET_STATE_NOT_ACTIVE` |
| Balance | amount <= AVAILABLE_BALANCE | PS v2.1 §4.6, INV-PS-20 | `INSUFFICIENT_BALANCE` |
| Amount positive | amount > 0 | PS §4.6 | `INVALID_AMOUNT` |
| Mutation priority | no higher-priority debit claim pending | PS v2.1 §4.4 (transfer = priority 5, lowest) | `HIGHER_PRIORITY_PENDING` |

### Success Response (200)

```jsonc
{
  "correlationId": "XFR-20260405-001",  // shared across both ledger entries. [PS §4.6]
  "walletDebit": {
    "entryType": "NETBOX_SECURITY_DEDUCTION",  // [PS §4.6]
    "amount": "₹2,000",
    "walletBalanceAfter": "₹16,450"
  },
  "depositCredit": {
    "entryType": "SECURITY_FROM_WALLET",       // [PS §4.6]
    "amount": "₹2,000",
    "depositBalanceAfter": "₹20,000"
  }
}
```

### Failure Response (422)

```jsonc
{
  "error": "TRANSFER_REJECTED",
  "reason": "WALLET_STATE_NOT_ACTIVE",
  // enum: "NOT_AUTHORIZED" | "WALLET_STATE_NOT_ACTIVE" | "INSUFFICIENT_BALANCE" | "INVALID_AMOUNT" | "HIGHER_PRIORITY_PENDING"
  "availableBalance": 1525000           // paise (int64). Error context.
}
```

---

## 1.7 GET /wallet/bank-account — Bank Account Details

```jsonc
// GET /wallet/bank-account
// Auth: Owner OR Admin (both can view — Constitution §3 + PS v2.1 §4.8 INV-PS-24: Admin can view)
{
  "bankAccount": {
    "bankAccountId": "BA-20260115-001",   // nullable (null if no account). UUID. [PS v2.1 §4.8]
    "bankName": "HDFC Bank",              // nullable. [PS v2.1 §4.8]
    "accountNumberLastFour": "4321",      // nullable. Masked display. [PS v2.1 §4.8]
    "ifscCode": "HDFC0001234",            // nullable. [PS v2.1 §4.8]
    "accountHolderName": "Rajesh Kumar",  // nullable. Must match CSP legal name. [PS v2.1 §4.8]
    "state": "ACTIVE",                    // nullable. enum: "ACTIVE" | "INACTIVE" | null (no account). [PS v2.1 §4.8]
    "verified": true,                     // nullable. Verification status. [PS v2.1 §4.8]
    "createdAt": "2026-01-15T10:00:00+05:30",  // nullable. [PS v2.1 §4.8]
    "updatedAt": "2026-01-15T10:05:00+05:30"   // nullable. Last state change. [PS v2.1 §4.8]
  },
  "settlementCycleBinding": {
    "boundBankAccountId": "BA-20260115-001",  // nullable. Bank account bound for current settlement cycle. [PS v2.1 §4.8 INV-PS-25]
    "boundBankName": "HDFC Bank",             // nullable. Display.
    "changeEffectiveFrom": null               // nullable. ISO date. If bank changed mid-cycle, shows when new account takes effect. [PS v2.1 §4.8 INV-PS-25]
  },
  "permissions": {
    "canModify": true,                    // true only for Owner. Admin = false. [PS v2.1 §4.8 INV-PS-24]
    "role": "OWNER"                       // enum: "OWNER" | "ADMIN"
  }
}
```

---

## 1.8 POST /wallet/bank-account — Add or Update Bank Account

Owner-only. Adding a new account deactivates any existing ACTIVE account (INV-PS-22).

### Request

```jsonc
// POST /wallet/bank-account
// Auth: Owner ONLY (Constitution §3 + PS v2.1 §4.8 INV-PS-24: Admin cannot modify)
{
  "bankName": "SBI",                    // string. Required.
  "accountNumber": "12345678901234",    // string. Full account number. Required. Server stores masked.
  "ifscCode": "SBIN0001234",           // string. Required.
  "accountHolderName": "Rajesh Kumar"   // string. Required. Must match CSP legal name. [PS v2.1 §4.8]
}
```

### Validation Rules

| Gate | Rule | Source | Failure code |
|------|------|--------|-------------|
| Permission | role = OWNER | Constitution §3 + PS v2.1 §4.8 INV-PS-24 | `NOT_OWNER` |
| Name match | accountHolderName matches CSP legal name | PS v2.1 §4.8 | `NAME_MISMATCH` |
| Required fields | All fields non-empty | PS v2.1 §4.8 | `INVALID_INPUT` |

### Success Response (200)

```jsonc
{
  "bankAccountId": "BA-20260406-001",
  "bankName": "SBI",
  "accountNumberLastFour": "1234",      // server-masked
  "ifscCode": "SBIN0001234",
  "accountHolderName": "Rajesh Kumar",
  "state": "ACTIVE",                    // ACTIVE after verification passes. [PS v2.1 §4.8]
  "verified": true,
  "previousAccountDeactivated": true,   // true if a previous ACTIVE account was deactivated. [INV-PS-22]
  "settlementNote": null                // nullable. If mid-cycle: "New account takes effect from next settlement cycle". [INV-PS-25]
}
```

### Failure Response (422)

```jsonc
{
  "error": "BANK_ACCOUNT_REJECTED",
  "reason": "NOT_OWNER",
  // enum: "NOT_OWNER" | "NAME_MISMATCH" | "INVALID_INPUT" | "VERIFICATION_FAILED"
  // VERIFICATION_FAILED: bank verification did not pass. Account not activated. [PS v2.1 §4.8]
}
```

---

## 1.9 DELETE /wallet/bank-account — Deactivate Bank Account

Owner-only. Sets account to INACTIVE. CSP will not be able to withdraw until a new ACTIVE account exists.

### Request

```jsonc
// DELETE /wallet/bank-account
// Auth: Owner ONLY (Constitution §3 + PS v2.1 §4.8 INV-PS-24)
// No request body. Deactivates the current ACTIVE bank account.
```

### Validation Rules

| Gate | Rule | Source | Failure code |
|------|------|--------|-------------|
| Permission | role = OWNER | Constitution §3 + PS v2.1 §4.8 INV-PS-24 | `NOT_OWNER` |
| Exists | ACTIVE bank account exists | PS v2.1 §4.8 | `NO_ACTIVE_ACCOUNT` |

### Success Response (200)

```jsonc
{
  "bankAccountId": "BA-20260115-001",
  "state": "INACTIVE",
  "reason": "OWNER_DEACTIVATED",        // enum: "OWNER_DEACTIVATED". [PS v2.1 §4.8]
  "deactivatedAt": "2026-04-06T12:00:00+05:30",
  "withdrawalImpact": "NO_BANK_ACCOUNT" // withdrawal will be blocked until new account added. [INV-PS-23]
}
```

### Failure Response (422)

```jsonc
{
  "error": "DEACTIVATION_REJECTED",
  "reason": "NOT_OWNER",
  // enum: "NOT_OWNER" | "NO_ACTIVE_ACCOUNT"
}
```

---

# SECTION 2 — LABEL KEY REGISTRY

---

## 2.1 Wallet State Labels (Payment OS v2.1 §4.1)

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.state.active` | Active | सक्रिय |
| `wallet.state.hold` | On Hold | होल्ड पर |
| `wallet.state.frozen` | Frozen | फ़्रीज़ |
| `wallet.state.settling` | Exit Settlement | निकास निपटान |
| `wallet.state.closed` | Closed | बंद |

## 2.2 Wallet State Reason Labels (Compensation OS §3 + Exit OS §4.5)

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.reason.financialHold` | Financial hold — withdrawals paused | वित्तीय होल्ड — निकासी रुकी |
| `wallet.reason.payoutFrozen` | Payout frozen | भुगतान फ़्रीज़ |
| `wallet.reason.exitTriggered` | Exit in progress — settlement underway | निकास चालू — निपटान जारी |
| `wallet.reason.exitCompleted` | Exit complete — account closed | निकास पूर्ण — खाता बंद |

## 2.3 Withdrawal Blocked Reason Labels (Payment OS v2.1 §4, §4.5, §4.8 + Constitution §3)

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.blocked.walletStateNotActive` | Withdrawals paused due to account status | खाते की स्थिति के कारण निकासी रुकी |
| `wallet.blocked.noBankAccount` | No bank account linked — add one to withdraw | कोई बैंक खाता जुड़ा नहीं — निकासी के लिए जोड़ें |
| `wallet.blocked.notWithdrawalDay` | Today is not a withdrawal day | आज निकासी का दिन नहीं है |
| `wallet.blocked.insufficientBalance` | Insufficient balance | अपर्याप्त शेष राशि |
| `wallet.blocked.dailyLimitReached` | Daily withdrawal limit reached | दैनिक निकासी सीमा पूरी |
| `wallet.blocked.notOwner` | Only owner can withdraw | केवल मालिक ही निकासी कर सकते हैं |
| `wallet.blocked.settlementProcessing` | Settlement in progress — please try again shortly | निपटान चल रहा है — कुछ देर में पुनः प्रयास करें |
| `wallet.blocked.higherPriorityPending` | System processing in progress — please wait | सिस्टम प्रक्रिया चल रही है — कृपया प्रतीक्षा करें |

## 2.4 Withdrawal Status Labels (Payment OS v2.1 §4.5)

| Key | English | Hindi |
|-----|---------|-------|
| `withdrawal.status.completed` | Completed | पूर्ण |
| `withdrawal.status.failed` | Failed | विफल |

## 2.5 Withdrawal Failure Reason Labels (Payment OS v2.1 §4.5)

| Key | English | Hindi |
|-----|---------|-------|
| `withdrawal.failure.bankingFailure` | Bank transfer failed — please try again | बैंक ट्रांसफ़र विफल — कृपया पुनः प्रयास करें |

## 2.6 Wallet Ledger Entry Type Labels (Payment OS v2.1 §4.4 — canonical authoritative enum)

| Key | English | Hindi |
|-----|---------|-------|
| `txn.type.basePayout` | Recharge Earning | रिचार्ज कमाई |
| `txn.type.bonusCredit` | Bonus | बोनस |
| `txn.type.carryFee` | Idle Device Fee | खाली डिवाइस शुल्क |
| `txn.type.netboxSecurityDeduction` | Security Deposit Transfer | सिक्योरिटी जमा ट्रांसफ़र |
| `txn.type.fpvDeduction` | Deduction | कटौती |
| `txn.type.fpvReleased` | Deduction Reversal | कटौती वापसी |
| `txn.type.liabilityAutoAdjust` | Liability Adjustment | देनदारी समायोजन |
| `txn.type.interventionCredit` | Recovery Support | रिकवरी सहायता |
| `txn.type.settlementCorrection` | Settlement Correction | निपटान सुधार |
| `txn.type.withdrawal` | Withdrawal | निकासी |

## 2.7 Deposit Ledger Entry Type Labels (Payment OS v2.1 §7.2)

| Key | English | Hindi |
|-----|---------|-------|
| `deposit.type.initialDeposit` | Initial Security Deposit | प्रारंभिक सिक्योरिटी जमा |
| `deposit.type.deviceIssued` | Device Issued | डिवाइस जारी |
| `deposit.type.deviceReturnCredit` | Device Return Credit | डिवाइस वापसी क्रेडिट |
| `deposit.type.damageClaim` | Damage Claim | क्षति दावा |
| `deposit.type.lossRecovery` | Loss Recovery | हानि वसूली |
| `deposit.type.securityPaid` | Security Deposit Payment | सिक्योरिटी जमा भुगतान |
| `deposit.type.securityFromWallet` | Transfer from Wallet | वॉलेट से ट्रांसफ़र |
| `deposit.type.depositForfeiture` | Device Write-off Forfeiture | डिवाइस राइट-ऑफ़ जब्ती |
| `deposit.type.settlementRelease` | Exit Settlement Release | निकास निपटान रिलीज़ |

## 2.8 Settlement Labels (Payment OS v2.1 §4.4, §5.1)

| Key | English | Hindi |
|-----|---------|-------|
| `settlement.status.open` | Accumulating | जमा हो रहा है |
| `settlement.status.locked` | Locked — amount final | लॉक — राशि पक्की |
| `settlement.status.settled` | Settled | निपटाया गया |
| `settlement.badge.provisional` | Provisional | अनंतिम |
| `settlement.badge.strict` | Strict | निश्चित |
| `settlement.posture.verified` | Verified | सत्यापित |
| `settlement.posture.unverified` | Pending Verification | सत्यापन लंबित |

## 2.9 Bank Account Labels (Payment OS v2.1 §4.8)

| Key | English | Hindi |
|-----|---------|-------|
| `bank.state.active` | Active | सक्रिय |
| `bank.state.inactive` | Inactive | निष्क्रिय |
| `bank.deactivation.ownerDeactivated` | Deactivated by you | आपके द्वारा निष्क्रिय |
| `bank.deactivation.verificationFailed` | Verification failed | सत्यापन विफल |
| `bank.label.bankName` | Bank Name | बैंक का नाम |
| `bank.label.accountNumber` | Account Number | खाता संख्या |
| `bank.label.ifsc` | IFSC Code | IFSC कोड |
| `bank.label.holderName` | Account Holder | खाताधारक |
| `bank.label.settlementBound` | Bound for current settlement | वर्तमान निपटान के लिए बाध्य |
| `bank.label.changeEffective` | Change effective from next cycle | बदलाव अगले चक्र से प्रभावी |

## 2.10 CTA Labels (Module Design §4.1 + §4.8)

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.cta.withdraw` | Withdraw | निकासी करें |
| `wallet.cta.transferToDeposit` | Add to Security | सिक्योरिटी में जोड़ें |
| `wallet.cta.addBankAccount` | Add Bank Account | बैंक खाता जोड़ें |
| `wallet.cta.changeBankAccount` | Change Bank Account | बैंक खाता बदलें |
| `wallet.cta.deactivateBankAccount` | Remove Bank Account | बैंक खाता हटाएँ |

## 2.11 Navigation / UI Labels

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.nav.home` | Wallet | वॉलेट |
| `wallet.nav.earnings` | Earnings | कमाई |
| `wallet.nav.deposit` | Security Deposit | सिक्योरिटी जमा |
| `wallet.nav.withdrawals` | Withdrawals | निकासी |
| `wallet.nav.bankAccount` | Bank Account | बैंक खाता |
| `wallet.label.walletBalance` | Total Balance | कुल शेष |
| `wallet.label.availableBalance` | Withdrawable | निकालने योग्य |
| `wallet.label.reserved` | Reserved for Settlement | निपटान के लिए आरक्षित |
| `wallet.label.liability` | Pending Dues | बकाया देनदारी |
| `wallet.label.depositBalance` | Deposit Balance | जमा शेष |
| `wallet.label.nextSettlement` | Next Settlement | अगला निपटान |
| `wallet.label.lastSettlement` | Last Settlement | पिछला निपटान |
| `wallet.label.nextWithdrawalDay` | Next Withdrawal Day | अगला निकासी दिन |
| `wallet.label.remainingToday` | Remaining Today | आज बाकी |

---

# SECTION 3 — INVARIANTS

---

## 3.1 State Invariants (Payment OS v2.1 §4.1)

| ID | Invariant |
|---|---|
| INV-SC-01 | `walletState` is always one of: `ACTIVE`, `HOLD`, `FROZEN`, `SETTLING`, `CLOSED`. No other value. [PS §4.1] |
| INV-SC-02 | When `walletState = ACTIVE`, `canWithdraw` may be true (if all gates pass). When `walletState` is HOLD, FROZEN, SETTLING, or CLOSED, `canWithdraw` must be false. Only ACTIVE allows withdrawal. [PS §4.1: HOLD = "Withdrawals blocked"; PS §4: only "wallet state = ACTIVE" permits.] |
| INV-SC-03 | `walletState` exclusively follows Compensation posture via COMP_POSTURE_CHANGED (HOLD, FROZEN) or Exit OS lifecycle (SETTLING, CLOSED). Server never independently sets walletState. [INV-PAY-11] |
| INV-SC-04 | When `walletState = HOLD`, `walletStateReason` must be `FINANCIAL_HOLD`. [Compensation OS §3: COMP_STATE_FINANCIAL_HOLD] |
| INV-SC-05 | When `walletState = FROZEN`, `walletStateReason` must be `PAYOUT_FROZEN`. [Compensation OS §3: COMP_STATE_PAYOUT_FROZEN] |
| INV-SC-06 | When `walletState = SETTLING`, `walletStateReason` must be `EXIT_TRIGGERED`. [Exit OS: S5 entry] |
| INV-SC-07 | When `walletState = CLOSED`, `walletStateReason` must be `EXIT_COMPLETED`. [Exit OS: S6 complete] |
| INV-SC-08 | When `walletState = ACTIVE`, `walletStateReason` must be null. |
| INV-SC-09 | FROZEN exit follows §4.1 posture mapping: FULL/BONUS_SUSPENDED→ACTIVE, FINANCIAL_HOLD→HOLD. Not always to ACTIVE. [PS v2.1 §4.2] |
| INV-SC-10 | SETTLING is irreversible. Posture changes during SETTLING are recorded for audit but do not alter wallet state. Only EXIT_COMPLETED transitions to CLOSED. [PS v2.1 §4.2] |

## 3.2 Balance Invariants (Payment OS v2.1 §4.4, §5.2)

| ID | Invariant |
|---|---|
| INV-SC-11 | `availableBalance` = `walletBalance` - `reservedForSettlement`. Always. [PS §4.4] |
| INV-SC-12 | `walletBalance` >= 0 at all times. [INV-PAY-02] |
| INV-SC-13 | `reservedForSettlement` >= 0 and <= `walletBalance`. |
| INV-SC-14 | `availableBalance` >= 0. Derived from INV-SC-11 + INV-SC-13. |
| INV-SC-15 | `pendingLiability` >= 0. No negative liability. |
| INV-SC-16 | `balance` = `creditedBalance` - `claimedBalance` in GET /wallet/deposit response. |

## 3.3 Withdrawal Invariants (Payment OS v2.1 §4.5)

| ID | Invariant |
|---|---|
| INV-SC-17 | Every withdrawal has exactly two possible outcomes: `COMPLETED` or `FAILED`. No other status. No INITIATED. [INV-PS-17] |
| INV-SC-18 | Withdrawal is atomic: bank success → wallet debited + COMPLETED. Bank failure → wallet unchanged + FAILED. No intermediate state. No reservation. [ASM-PAY-06] |
| INV-SC-19 | `completedAt` is non-null only when status = `COMPLETED`. Null otherwise. |
| INV-SC-20 | `failedAt` and `failureReason` are non-null only when status = `FAILED`. Null otherwise. |
| INV-SC-21 | `failureReason` is: `BANKING_FAILURE`. Single failure cause in atomic model. [PS v2.1 §4.5: "bank rejected or unavailable"] |
| INV-SC-22 | `withdrawalId` is globally unique. No two withdrawals share an ID. |
| INV-SC-23 | No automatic retry on failure. CSP must initiate a new withdrawal manually. [PS v2.1 §4.5] |

## 3.4 Withdrawal Schedule Invariants (Payment OS v2.1 §4)

| ID | Invariant |
|---|---|
| INV-SC-24 | If `isWithdrawalDay = false`, `canWithdraw` must be false and `blockedReason` must be `NOT_WITHDRAWAL_DAY` (unless higher-priority block applies). |
| INV-SC-25 | `withdrawalsToday` + `remainingToday` = `maxWithdrawalsPerDay`. Always. |
| INV-SC-26 | If `remainingToday = 0`, `canWithdraw` must be false. |
| INV-SC-27 | `nextWithdrawalDay` is null when `isWithdrawalDay = true`. Populated otherwise. |
| INV-SC-28 | On a day that is both settlement processing and withdrawal day, settlement must complete for that CSP before withdrawal is evaluated. [PS v2.1 §4.4 ordering rule] |

## 3.5 Wallet Mutation Priority Invariants (Payment OS v2.1 §4.4)

| ID | Invariant |
|---|---|
| INV-SC-29 | Wallet mutation priority order is: (1) Liability auto-adjust, (2) Settlement reservation, (3) Carry fee/FPV deduction, (4) Withdrawal, (5) Cross-ledger transfer. Complete, non-cyclic total order. [PS v2.1 §4.4] |
| INV-SC-30 | Priority is enforced per-event at execution time, not batch-wide. Each mutation checks for higher-priority claims before executing. |
| INV-SC-31 | Priority governs competing debit claims only. Incoming credits are not subject to debit priority — applied first, then liability auto-adjust consumes. [PS v2.1 §4.4 scope clarification] |

## 3.6 Cross-Ledger Transfer Invariants (Payment OS v2.1 §4.6)

| ID | Invariant |
|---|---|
| INV-SC-32 | Transfer permitted only when `walletState = ACTIVE`. Blocked in HOLD, FROZEN, SETTLING, CLOSED. [INV-PS-20] |
| INV-SC-33 | Transfer amount must not exceed `AVAILABLE_BALANCE` (not WALLET_BALANCE — must respect settlement reservation). [INV-PS-20, PS v2.1 §4.6] |
| INV-SC-34 | Both ledger entries (wallet debit + deposit credit) share the same `correlationId`. [PS §4.6] |
| INV-SC-35 | Transfer is atomic — no intermediate state where funds exist in neither ledger. [INV-PS-19] |

## 3.7 Permission Invariants (Constitution §3)

| ID | Invariant |
|---|---|
| INV-SC-36 | Only `role = OWNER` can call `POST /wallet/withdraw`. Server must reject Admin with `NOT_OWNER`. |
| INV-SC-37 | Both `OWNER` and `ADMIN` can call `POST /wallet/deposit/transfer`. |
| INV-SC-38 | Both `OWNER` and `ADMIN` can call all GET endpoints (including GET /wallet/bank-account). |
| INV-SC-39 | Permission enforcement is server-side. App-side hiding is cosmetic only — server is authoritative. |

## 3.8 Settlement Invariants (Payment OS v2.1 §4.4, §5.1)

| ID | Invariant |
|---|---|
| INV-SC-40 | Settlement cycle status is one of: `OPEN`, `LOCKED`, `SETTLED`. No other value. |
| INV-SC-41 | Once `LOCKED`, settlement amount cannot change. [INV-PS-04, INV-PS-14] |
| INV-SC-42 | Settlement is atomic per-CSP wallet credit. No settlement state machine. [PS v2.1 §4.4 Settlement Atomicity] |
| INV-SC-43 | `reserveBadge` is `PROVISIONAL` when reserve mode = PROVISIONAL. `STRICT` when reserve mode = STRICT. [PS v2.1 §4.4] |
| INV-SC-44 | `postureVerificationStatus` is one of: `VERIFIED`, `UNVERIFIED`. No other value. [CS §3 POSTURE_UNVERIFIED] |

## 3.9 Ledger Entry Invariants (Payment OS v2.1 §4.4, §7.2)

| ID | Invariant |
|---|---|
| INV-SC-45 | `entryId` is globally unique across all wallet ledger entries. |
| INV-SC-46 | Wallet `entryType` is one of the 10 canonical types: `BASE_PAYOUT`, `BONUS_CREDIT`, `CARRY_FEE`, `LIABILITY_AUTO_ADJUST`, `NETBOX_SECURITY_DEDUCTION`, `FPV_DEDUCTION`, `FPV_RELEASED`, `INTERVENTION_CREDIT`, `SETTLEMENT_CORRECTION`, `WITHDRAWAL`. No other value. [PS v2.1 §4.4 Wallet Ledger Entry Types — authoritative enum] |
| INV-SC-47 | Deposit `entryType` is one of: `INITIAL_DEPOSIT`, `DEVICE_ISSUED`, `DEVICE_RETURN_CREDIT`, `DAMAGE_CLAIM`, `LOSS_RECOVERY`, `SECURITY_PAID`, `SECURITY_FROM_WALLET`, `DEPOSIT_FORFEITURE`, `SETTLEMENT_RELEASE`. 9 types. No other value. [PS v2.1 §7.2] |
| INV-SC-48 | `direction` is one of: `CREDIT`, `DEBIT`. No other value. |
| INV-SC-49 | In GET responses, all amounts are display-formatted strings. In POST requests, amounts are paise (int64, positive). In error responses, amounts are paise. [Constitution §13 Rule 1] |
| INV-SC-50 | `connectionId` is non-null only for `BASE_PAYOUT` and `BONUS_CREDIT`. Null for all other wallet entry types. |
| INV-SC-51 | `netboxId` is non-null for `CARRY_FEE`, `NETBOX_SECURITY_DEDUCTION` (wallet) and `DEVICE_ISSUED`, `DEVICE_RETURN_CREDIT`, `DAMAGE_CLAIM`, `LOSS_RECOVERY`, `DEPOSIT_FORFEITURE` (deposit). Null otherwise. |
| INV-SC-52 | `conditionRef` is non-null only for deposit entries `DAMAGE_CLAIM`, `LOSS_RECOVERY`, and `DEPOSIT_FORFEITURE`. Null otherwise. |
| INV-SC-53 | Every ledger entry is immutable once written. No updates, no deletes. [INV-PAY-04, E1] |
| INV-SC-54a | `correctionRef` is non-null only for wallet entries with `entryType = SETTLEMENT_CORRECTION`. Null for all other types. [PS v2.1 §4.4] |
| INV-SC-54b | `SETTLEMENT_CORRECTION` can be either CREDIT or DEBIT. Direction field disambiguates. [PS v2.1 §4.4] |

## 3.10 Exit Invariants (Exit OS §4.5, Payment OS v2.1 §4.7)

| ID | Invariant |
|---|---|
| INV-SC-55 | `walletState = SETTLING` is entered only via EXIT_TRIGGER_TRANCHE_1 from Exit OS (S5 entry). If wallet is mid-operation, current operation completes first. [PS v2.1 §4.2] |
| INV-SC-56 | `walletState = CLOSED` is entered only via EXIT_COMPLETED (S6). No other path. |
| INV-SC-57 | CLOSED is terminal. No transition out of CLOSED. |
| INV-SC-58 | In SETTLING state, no withdrawals, no transfers, no bank account changes. All CSP actions blocked. |

## 3.11 Display Formatting Invariants

| ID | Invariant |
|---|---|
| INV-SC-59 | All timestamps are ISO 8601 with timezone (+05:30). App renders in local format. |
| INV-SC-60 | All enum values are UPPER_SNAKE_CASE. App maps to label keys for display. Never renders raw enum. |
| INV-SC-61a | Nullable fields are explicitly null in JSON (not absent). App must handle null for every nullable field. |

## 3.12 Bank Account Invariants (Payment OS v2.1 §4.8)

| ID | Invariant |
|---|---|
| INV-SC-62 | At most 1 ACTIVE bank account per CSP at any time. Adding a new account deactivates the previous. [INV-PS-22] |
| INV-SC-63 | Withdrawal gate requires exactly 1 ACTIVE bank account. No bank account = `NO_BANK_ACCOUNT` rejection. [INV-PS-23] |
| INV-SC-64 | Only `role = OWNER` can call POST /wallet/bank-account and DELETE /wallet/bank-account. Server must reject Admin with `NOT_OWNER`. [INV-PS-24] |
| INV-SC-65 | Admin can call GET /wallet/bank-account (view only). [INV-PS-24: "Admin can view bank account details but cannot modify"] |
| INV-SC-66 | Settlement uses the bank account ACTIVE at SETTLEMENT_LOCKED time. Mid-cycle bank account change takes effect from next settlement cycle. [INV-PS-25] |
| INV-SC-67 | Bank account `state` is one of: `ACTIVE`, `INACTIVE`. No other value. [PS v2.1 §4.8] |
| INV-SC-68 | Bank account deactivation `reason` is one of: `OWNER_DEACTIVATED`, `VERIFICATION_FAILED`. No other value. [PS v2.1 §4.8 BANK_ACCOUNT_DEACTIVATED payload] |
| INV-SC-69 | `hasBankAccount` in withdrawalEligibility is true if and only if exactly 1 ACTIVE bank account exists. [PS v2.1 §4.8, INV-PS-22, INV-PS-23] |
| INV-SC-69a | GET /wallet `blockedReason` and POST /wallet/withdraw rejection `reason` use the same canonical gate priority order: NOT_OWNER > WALLET_STATE_NOT_ACTIVE > NO_BANK_ACCOUNT > NOT_WITHDRAWAL_DAY > INSUFFICIENT_BALANCE > DAILY_LIMIT_REACHED > SETTLEMENT_PROCESSING. For any given CSP state, both endpoints must report the same first-failing gate. |
| INV-SC-70 | If `hasBankAccount = false`, `canWithdraw` must be false and `blockedReason` must be `NO_BANK_ACCOUNT` (unless higher-priority block applies: NOT_OWNER or WALLET_STATE_NOT_ACTIVE). |

---

# SECTION 4 — BEHAVIORAL ASSERTIONS

Compiled from Wallet Module Design v1.2 §1, §3.2, §3.3, §3.4, §3.5, §4.1, §6, §8.

---

## 4.1 Active States

### ACTIVE — Initiate Withdrawal

```
State: ACTIVE (wallet state)

System intent:
  CSP can see withdrawable amount and take withdrawal action when eligible,
  achieving cash flow control and financial trust.
  [Module Design §1.2]

Expected behavior:
  CSP opens wallet, sees AVAILABLE_BALANCE, checks withdrawal eligibility
  (is it a withdrawal day? is balance > 0? am I Owner? do I have a bank
  account?), and initiates withdrawal. Result is immediate — COMPLETED or FAILED.
  [Module Design §3.2 + PS v2.1 §4.5: atomic, no intermediate state.
   v3.0: bank account gate added per §4.5 step 1 + INV-PS-23]

Time constraint:
  Next settlement date, next withdrawal day, remaining withdrawals today,
  bank account status visible on card. CSP sees all timing info within
  2 seconds of opening wallet.
  [Module Design §3.4 + §8 Q1: "within 2 seconds"]

Allowed deviations:
  - CSP checks balance but does NOT withdraw (information-only visit). Valid.
  - CSP initiates cross-ledger transfer instead. Valid alternate action in ACTIVE state.
  - CSP adds/changes bank account before withdrawing. Valid prerequisite action.
  [Module Design §3.2: withdrawal, transfer, and bank account management allowed in ACTIVE]

Failure signals:
  - CSP attempts withdrawal without bank account → CONFUSION (NO_BANK_ACCOUNT not communicated)
  - CSP attempts withdrawal on non-withdrawal day → CONFUSION (schedule not visible)
  - CSP attempts withdrawal as Admin → CONFUSION (permission not communicated)
  - CSP attempts withdrawal exceeding AVAILABLE_BALANCE → INCORRECT (confused with WALLET_BALANCE)
  - CSP attempts withdrawal during settlement batch → CONFUSION (SETTLEMENT_PROCESSING reason not clear)
  - CSP calls ops asking "when can I withdraw?" → DELAY (schedule info not visible)
  [Module Design §3.3 + §6: Invisible, Incorrect, Misrouted, Blocked by timing]

Structural consequence:
  If CSP does not act: balance accumulates. Liability auto-adjusts. Settlement
  happens on schedule. If withdrawal attempted during settlement batch,
  WITHDRAWAL_DELAYED_BY_SETTLEMENT returned — CSP retries. No negative
  consequence for inaction.
  [Module Design §3.3: ACTIVE consequence]

Acceptance test:
  CSP can answer "कितना निकाल सकता हूँ और कब?" within 2 seconds of opening
  wallet, without calling ops or navigating to another screen.
  [Module Design §8 Q1]
```

### ACTIVE — Cross-Ledger Transfer

```
State: ACTIVE (wallet state)

System intent:
  CSP can transfer wallet balance to security deposit pool for additional
  device issuance.
  [Module Design §1.2 + §4.1]

Expected behavior:
  CSP navigates to deposit screen, initiates transfer of specified amount
  from wallet to deposit pool. Owner or Admin can perform. Amount must not
  exceed AVAILABLE_BALANCE (respects settlement reservation).
  [Module Design §3.2 + PS v2.1 §4.6 INV-PS-20]

Time constraint:
  Transfer is atomic — immediate confirmation or rejection.

Allowed deviations:
  None. One path: enter amount, confirm, done.

Failure signals:
  - CSP attempts transfer when wallet state != ACTIVE → CONFUSION
  - CSP attempts transfer exceeding AVAILABLE_BALANCE → INCORRECT
  [Module Design §6: Incorrect]

Structural consequence:
  If CSP does not transfer: no consequence. Optional action.
  [Module Design §3.3: ACTIVE, "no negative consequence"]

Acceptance test:
  CSP can complete wallet-to-deposit transfer in one action, seeing both
  balances update immediately.
  [Module Design §8 Q4]
```

### ACTIVE — Bank Account Management

```
State: ACTIVE (wallet state)

System intent:
  CSP Owner can add, change, or deactivate bank account to enable/control
  withdrawal routing.
  [Module Design §4.1 + PS v2.1 §4.8]

Expected behavior:
  CSP Owner navigates to bank account screen. If no account exists, adds one
  (required for withdrawals). If account exists, can change (new account
  replaces old — INV-PS-22) or deactivate. Verification must pass before
  ACTIVE. Admin can view but cannot modify (INV-PS-24).
  [Module Design §4.1 + PS v2.1 §4.8]

Time constraint:
  Bank account add/change completes synchronously (including verification).
  CSP sees result immediately.

Allowed deviations:
  - CSP views bank account details without modifying (information-only visit). Valid.
  [Module Design §3.2: bank account management is optional when account already exists]

Failure signals:
  - Admin attempts to add/change/deactivate → CONFUSION (Owner-only not communicated)
  - CSP adds account but verification fails → CONFUSION (verification process not clear)
  - CSP doesn't realize mid-cycle change takes effect next cycle → CONFUSION (settlement-cycle binding not visible)
  [Module Design §4.1 + §4.2: Admin restriction; PS v2.1 §4.8 INV-PS-25: settlement-cycle binding]

Structural consequence:
  If CSP does not add bank account: withdrawals blocked (NO_BANK_ACCOUNT).
  If CSP does not change/deactivate: no consequence — existing account continues.
  [PS v2.1 §4.8 INV-PS-23: withdrawal requires active bank account]

Acceptance test:
  CSP Owner can add a bank account and see it reflected as ACTIVE, enabling
  the withdrawal CTA, in a single session without ops support.
  [Module Design §8 Q5 + PS v2.1 §4.8]
```

---

## 4.2 Passive States

### HOLD

```
State: HOLD (wallet state)

System intent:
  Awareness. CSP should know wallet is under financial hold and cannot
  withdraw. Balance continues accumulating.

Expected behavior:
  Glance, understand "my withdrawals are paused due to a financial hold,
  but my money is still being credited", move on.
  [Module Design §3.5 + Surface Contract: walletStateReason = FINANCIAL_HOLD]

Time constraint:
  Comprehension ≤ 3 seconds. Reason line visible without navigating.

Failure signals:
  - CSP taps where withdraw CTA would be → CONFUSION (CTA absent, not disabled)
  - CSP contacts support asking "why can't I withdraw?" → reason line unclear
  - CSP doesn't notice balance is still accumulating → INVISIBLE
  [Module Design §3.5 + §6 Stuck: "Wallet in HOLD — CSP doesn't understand why"]

Structural consequence:
  Balance accumulates but not withdrawable. If posture changes to
  FULL/BONUS_SUSPENDED → ACTIVE. If posture changes to PAYOUT_FROZEN → FROZEN.
  [Module Design §3.3: HOLD consequence]
```

### FROZEN

```
State: FROZEN (wallet state)

System intent:
  Awareness. CSP should know wallet is frozen due to payout freeze.
  All payouts blocked. Balance continues accruing.

Expected behavior:
  Glance, understand "my payouts are frozen, this is more severe than hold,
  but credits are still accruing", move on.
  [Module Design §3.5 + Surface Contract: walletStateReason = PAYOUT_FROZEN]

Time constraint:
  Comprehension ≤ 3 seconds.

Failure signals:
  - CSP taps where withdraw CTA would be → CONFUSION
  - CSP contacts support asking "why is everything frozen?" → reason line unclear
  - CSP doesn't understand difference between HOLD and FROZEN → CONFUSION
  [Module Design §3.5 FROZEN: "Payout frozen" + §3.3: "Withdrawals remain blocked".
  Note: §6 Stuck row does not explicitly mention FROZEN — derived from §3.3 + §3.5.]

Structural consequence:
  Balance accumulates. Withdrawals blocked. If posture returns to
  FULL/BONUS_SUSPENDED → ACTIVE. If posture changes to FINANCIAL_HOLD → HOLD.
  If exit triggered → SETTLING.
  [Module Design §3.3: FROZEN consequence — v2.1 posture mapping]
```

---

## 4.3 Terminal / Departing States

### SETTLING

```
State: SETTLING (wallet state)

System intent:
  Confirmation. Exit settlement in progress. System executing tranches.
  Irreversible. Posture changes recorded but do not alter state.

Expected behavior:
  CSP sees "Exit settlement in progress", understands system is processing
  final dues. No action possible (no withdrawals, no transfers, no bank
  account changes).
  [Module Design §3.5 + PS v2.1 §4.2: SETTLING is irreversible]

Time constraint:
  Display until EXIT_COMPLETED (S6). P36 absolute cap guarantees bounded time.

Failure signals:
  - CSP contacts support asking "when will my money come?" → DELAY (tranche timeline not visible)
  - CSP attempts any action → CONFUSION (no actions in SETTLING)
```

### CLOSED

```
State: CLOSED (wallet state)

System intent:
  Confirmation. Exit complete. All dues settled or POST_EXIT_RECOVERABLE_DUE
  recorded. Wallet archived. Card exits feed.

Expected behavior:
  CSP sees final summary, card exits after dismiss_after_seconds (server-configured).

Time constraint:
  Display duration: dismiss_after_seconds (server-configured).
```

### COMPLETED (Withdrawal)

```
State: COMPLETED (withdrawal outcome)

System intent:
  Confirmation. Withdrawal succeeded atomically. Bank confirmed. Wallet debited.

Expected behavior:
  CSP sees confirmation with amount, timestamp, and bank account used.
  Balance already updated (atomic — no delay between debit and confirmation).

Time constraint:
  Immediate — result arrives synchronously with the request. [ASM-PAY-06]
```

### FAILED (Withdrawal)

```
State: FAILED (withdrawal outcome)

System intent:
  Confirmation. Withdrawal failed. Wallet unchanged. CSP may retry manually.

Expected behavior:
  CSP sees failure reason (BANKING_FAILURE), understands wallet was NOT
  debited, may initiate a new withdrawal if eligible.
  [PS v2.1 §4.5: "No automatic retry. CSP initiates a new withdrawal."]

Time constraint:
  Immediate — result arrives synchronously.

Failure signals:
  - CSP doesn't realize wallet is unchanged → INVISIBLE (balance not visually confirmed)
  - CSP contacts support instead of retrying → CONFUSION (retry path not clear)
  [Module Design §6: Delayed = "Doesn't know withdrawal was rejected"]
```

---

## 4.4 Determinism Test

| State | One correct outcome? | Status |
|---|---|---|
| ACTIVE (withdrawal) | One intent, one path. Gates may block — deterministic single reason. Bank account gate added (v3.0). | ✅ Deterministic |
| ACTIVE (transfer) | One intent, one path. | ✅ Deterministic |
| ACTIVE (bank account) | One intent per action (add/change/deactivate). Each is one path. | ✅ Deterministic |
| HOLD | No action. One understanding. | ✅ Deterministic |
| FROZEN | No action. One understanding. | ✅ Deterministic |
| SETTLING | No action. One understanding. | ✅ Deterministic |
| CLOSED | Terminal. | ✅ Deterministic |
| COMPLETED | Terminal. Immediate. | ✅ Deterministic |
| FAILED | Terminal. Immediate. May retry (new ACTIVE action). | ✅ Deterministic |

**All states ✅ Deterministic.** No non-deterministic states. Proceed to Visual Spec.

---

## DESIGN QUESTIONS

### Resolved from existing documents (DQ pre-check Steps 1-4)

| ID | Question | Resolved from | Answer |
|---|---|---|---|
| DQ-01 | Settlement line-item breakdown on home? | Module Design §7 (Non-Scope) | **No.** Total on `/wallet`. Line items in `/wallet/earnings`. |
| DQ-02 | Liability type breakdown on home? | Module Design §7 (Non-Scope) | **No.** Total on home. Breakdown in drill-down. |
| DQ-03 | Deposit cashStatus visible to CSP? | Module Design §2.3 / PS visibility rules | **No.** Internal only. CSP sees reserveBadge. |
| DQ-05 | Exact P175/P193/P194 values? | Module Design §2.2: parameters are runtime config | **Not a contract question.** Contract defines field shapes. |
| DQ-06 | Withdrawal failure reasons beyond BANKING_FAILURE? | PS v2.1 §4.5: atomic model has single failure cause | **No.** Bank failure is the only failure in atomic model. Pre-execution gate failures (NOT_OWNER etc.) are validation rejections, not withdrawal failures. |
| DQ-07 | Should bank account verification be async? | PS v2.1 §4.8: "Verification must pass before ACTIVE" | **No.** Verification is synchronous per OS. ACTIVE only after verification passes. |
| DQ-08 | Should withdrawal history show which bank account was used? | PS v2.1 §4.5 WITHDRAWAL_COMPLETED payload + §4.8 entity | **Yes.** Bank name + last 4 digits included in withdrawal history (v3.0 addition). Derived from bank account at execution time. |

### Open (requires founder decision)

| ID | Question | Context | Decision |
|---|---|---|---|
| DQ-04 | Should `GET /wallet/earnings` support filtering by `entryType`? | Not in any OS spec or module template. | **No filter in v1. Group by cycle.** (Founder decision: 2026-04-05) |

---

## PENDING CONFIRMATIONS

| ID | Item | Source gap | Action needed |
|---|---|---|---|
| ~~PC-01~~ | ~~WRITE_OFF deposit entry type~~ | **RESOLVED in v3.0.** PS v2.1 §7.2 names `DEPOSIT_FORFEITURE` triggered by ASSET_LIABILITY_SETTLED. | ~~No longer pending.~~ |
| PC-02 | Wallet ledger entry type names | PS v2.1 §4.4 now provides canonical authoritative enum (10 types). However: INTERVENTION_CREDIT, SETTLEMENT_CORRECTION, WITHDRAWAL are new in v2.1. Build spec must confirm these names match backend implementation. | Build spec must confirm entry type enum names match v2.1 canonical list |

---

*Wallet Surface Contract v3.0 | April 6, 2026*
*Source: Payment OS v2.1, Compensation OS v1.9, Asset Custody OS v1.5, Exit OS v1.7, Constitution v2.1 §3 + §13*
*70 invariants. 9 states asserted. All ✅ Deterministic. 1 pending confirmation (PC-02). 1 open DQ (resolved by founder).*
*v2.0 → v3.0: Bank account entity (3 endpoints). 10-type canonical wallet entry enum. DEPOSIT_FORFEITURE resolves PC-01. NO_BANK_ACCOUNT withdrawal gate. INTERVENTION_SUPPORT → INTERVENTION_CREDIT. SETTLEMENT_CORRECTION + WITHDRAWAL entry types added.*
