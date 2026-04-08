# WALLET SURFACE CONTRACT v2.1

**Module:** Wallet (All 6 Screens + Bank Account)
**Version:** v2.1
**Generated:** 2026-04-06
**Primary OS:** Payment & Settlement OS v2.1 LOCKED
**Secondary OSes:** Compensation OS v1.9 LOCKED, Asset Custody OS v1.5 LOCKED
**Tertiary OS:** Exit OS v1.7 LOCKED
**Removed:** Enforcement & FPV OS (all freeze signals route through Compensation posture — INV-PAY-11)
**Constitution:** v2.1 §3 (permissions) + §13 (no business logic in app)
**Rule:** This contract is the ONLY document both backend and UX build against.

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

  // === Withdrawal Eligibility (Payment OS v2.1 §4) ===
  "withdrawalEligibility": {
    "canWithdraw": true,                // derived gate: walletState=ACTIVE AND hasBankAccount AND isWithdrawalDay AND availableBalance>0 AND remainingToday>0 AND isOwner
    "hasBankAccount": true,             // true if exactly 1 ACTIVE bank account exists. [PS v2.1 §4.8, INV-PS-23]
    "isWithdrawalDay": true,            // today ∈ P175 (P_PA_WITHDRAWAL_DAYS). [PS §4]
    "nextWithdrawalDay": null,          // ISO date. null if today is withdrawal day. Populated otherwise. [PS §4 CSP visibility]
    "withdrawalsToday": 0,              // count of withdrawals completed/failed today. [PS §4 P176]
    "maxWithdrawalsPerDay": 1,          // P176 (P_PA_MAX_WITHDRAWALS_PER_DAY). Default=1 [PS v2.1 TRD-PAY-08]
    "remainingToday": 1,                // maxWithdrawalsPerDay - withdrawalsToday. Derived.
    "minimumWithdrawal": "₹0",         // display-formatted. Rs.0 — any positive balance withdrawable. [PS §5.1]
    "blockedReason": null               // nullable. Populated when canWithdraw=false.
    // enum: "WALLET_STATE_NOT_ACTIVE" | "NO_BANK_ACCOUNT" | "NOT_WITHDRAWAL_DAY" | "INSUFFICIENT_BALANCE" | "DAILY_LIMIT_REACHED" | "NOT_OWNER" | "SETTLEMENT_PROCESSING"
    // [PS §4 + PS v2.1 §4.8 INV-PS-23 + Constitution §3]
  },

  // === Bank Account (Payment OS v2.1 §4.8) ===
  "bankAccount": {
    "hasBankAccount": true,             // true if exactly 1 ACTIVE bank account. [INV-PS-22]
    "bankName": "HDFC Bank",            // nullable. null if no active account.
    "accountNumberLastFour": "4321",    // nullable. Masked display. [PS v2.1 §4.8]
    "accountHolderName": "Ramesh Kumar", // nullable. Must match CSP legal name. [PS v2.1 §4.8]
    "state": "ACTIVE"                   // nullable. enum: "ACTIVE" | "INACTIVE" | null (no account)
  },

  // === Permission Context (Constitution §3) ===
  "permissions": {
    "canWithdraw": true,                // true only for Owner. Admin = false. [Constitution §3]
    "canTransferToDeposit": true,       // true for Owner + Admin. [Constitution §3: Admin can add money]
    "canModifyBankAccount": true,       // true only for Owner. Admin = false. [PS v2.1 §4.8, INV-PS-24, Constitution §3]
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
      // Canonical authoritative enum (PS v2.1 §4.4 Wallet Ledger Entry Types — 10 types):
      // enum (credits): "BASE_PAYOUT" | "BONUS_CREDIT" | "FPV_RELEASED" | "INTERVENTION_CREDIT" | "SETTLEMENT_CORRECTION"
      // enum (debits): "CARRY_FEE" | "NETBOX_SECURITY_DEDUCTION" | "FPV_DEDUCTION" | "LIABILITY_AUTO_ADJUST" | "SETTLEMENT_CORRECTION" | "WITHDRAWAL"
      // [PS v2.1 §4.4 — authoritative enum. Downstream artifacts must use these exact names.]
      // Note: SETTLEMENT_CORRECTION can be credit or debit (correction_ref links to original). [PS v2.1 §4.4]
      // Note: FPV_DEDUCTION and FPV_RELEASED arrive as Compensation OS debit instructions — Payment OS is reason-agnostic. [PS v2.1 §4.6]
      "amount": "₹300",                // display-formatted. C01 = ₹300 per recharge. [CS §4 C01]
      "direction": "CREDIT",            // enum: "CREDIT" | "DEBIT"
      "timestamp": "2026-04-02T14:30:00+05:30",
      "sourceRef": "RCHG-20260402-042",
      "description": null,              // nullable. Server-sent display string for special entries.
      "connectionId": "CONN-1042",      // nullable. Present for BASE_PAYOUT, BONUS_CREDIT only.
      "netboxId": null,                 // nullable. Present for CARRY_FEE, NETBOX_SECURITY_DEDUCTION only.
      "cycleId": "SC-2026-W14-A"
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
      "cycleId": "SC-2026-W14-A"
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
      // [PS v2.1 §7.2]
      // DEPOSIT_FORFEITURE (v2.1): device write-off deposit forfeiture. Triggered by ASSET_LIABILITY_SETTLED from ACS. Not mapped to LOSS_RECOVERY. [PS v2.1 §7.2]
      "amount": "₹20,000",            // display-formatted. [PS §7.2]
      "direction": "CREDIT",           // enum: "CREDIT" | "DEBIT"
      "timestamp": "2026-01-15T10:00:00+05:30",
      "netboxId": null,                // nullable. Present for DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY.
      "conditionRef": null,            // nullable. Present for DAMAGE_CLAIM, LOSS_RECOVERY only. [PS §7.2 payload]
      // cashStatus: INTERNAL ONLY — not exposed to CSP. CSP sees reserveBadge on settlement.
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
| Bank account | exactly 1 ACTIVE bank account exists | PS v2.1 §4.5 step 1, §4.8, INV-PS-23 | `NO_BANK_ACCOUNT` |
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
  // NO_BANK_ACCOUNT: no active bank account. CSP must add one. [PS v2.1 §4.8, INV-PS-23]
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
      "walletBalanceAfter": "₹13,450"   // display-formatted. [PS §4.5 payload]
    },
    {
      "withdrawalId": "WD-20260401-003",
      "amount": "₹8,000",
      "status": "FAILED",
      "completedAt": null,
      "failedAt": "2026-04-01T09:00:02+05:30",
      "failureReason": "BANKING_FAILURE",
      "walletBalanceAfter": "₹16,200"   // display-formatted. Wallet unchanged on FAILED.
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
// Auth: Owner OR Admin (both can view — Constitution §3. Admin can view but cannot modify — INV-PS-24)
{
  "bankAccount": {
    "bankAccountId": "BA-20260115-001",  // nullable. null if no account ever added.
    "bankName": "HDFC Bank",             // [PS v2.1 §4.8]
    "accountNumberLastFour": "4321",     // masked display. [PS v2.1 §4.8]
    "ifscCode": "HDFC0001234",           // [PS v2.1 §4.8]
    "accountHolderName": "Ramesh Kumar", // must match CSP legal name. [PS v2.1 §4.8]
    "state": "ACTIVE",                   // enum: "ACTIVE" | "INACTIVE"
    // ACTIVE = verified, withdrawal proceeds route here. INACTIVE = deactivated or verification failed. [PS v2.1 §4.8]
    "verified": true,                    // [PS v2.1 §4.8]
    "createdAt": "2026-01-15T10:00:00+05:30",
    "updatedAt": "2026-01-15T10:00:00+05:30"
  },
  // null if CSP has never added a bank account
  "hasBankAccount": true,                // true if bankAccount != null AND state = ACTIVE. [INV-PS-22]

  "permissions": {
    "canModify": true,                   // true only for Owner. Admin = false. [INV-PS-24, Constitution §3]
    "role": "OWNER"
  },

  // Settlement-cycle binding warning (PS v2.1 §4.8, INV-PS-25)
  "settlementCycleWarning": null
  // nullable. Populated when active settlement cycle exists:
  // "Changes will take effect from next settlement cycle. Current cycle uses existing account."
}
```

---

## 1.8 POST /wallet/bank-account — Add or Change Bank Account

Owner-only. Adding a new account deactivates the previous one. [INV-PS-22]

### Request

```jsonc
// POST /wallet/bank-account
// Auth: Owner ONLY (Constitution §3: phone number and bank account are identity — Owner only. INV-PS-24)
{
  "bankName": "HDFC Bank",
  "accountNumber": "50100123456789",     // full account number. Server stores last 4 only for display.
  "ifscCode": "HDFC0001234",
  "accountHolderName": "Ramesh Kumar"    // must match CSP legal name.
}
```

### Validation Rules

| Gate | Rule | Source | Failure code |
|------|------|--------|-------------|
| Permission | role = OWNER | Constitution §3, INV-PS-24 | `NOT_OWNER` |
| Name match | accountHolderName matches CSP legal name | PS v2.1 §4.8 | `NAME_MISMATCH` |
| IFSC valid | ifscCode is valid bank branch code | PS v2.1 §4.8 | `INVALID_IFSC` |
| Account number | valid format for bank | PS v2.1 §4.8 | `INVALID_ACCOUNT_NUMBER` |

### Success Response (200)

```jsonc
// Verification must pass before ACTIVE. [PS v2.1 §4.8]
{
  "bankAccountId": "BA-20260406-002",
  "bankName": "HDFC Bank",
  "accountNumberLastFour": "6789",
  "ifscCode": "HDFC0001234",
  "accountHolderName": "Ramesh Kumar",
  "state": "ACTIVE",                    // ACTIVE after verification passes
  "verified": true,
  "previousAccountDeactivated": true,    // true if a previous ACTIVE account was deactivated. [INV-PS-22]
  "settlementCycleNote": null            // nullable. If mid-cycle: "Settlement uses previous account until next cycle." [INV-PS-25]
}
```

### Failure Response (422)

```jsonc
{
  "error": "BANK_ACCOUNT_REJECTED",
  "reason": "NOT_OWNER",
  // enum: "NOT_OWNER" | "NAME_MISMATCH" | "INVALID_IFSC" | "INVALID_ACCOUNT_NUMBER" | "VERIFICATION_FAILED"
  "detail": null                         // nullable. Additional context for verification failure.
}
```

---

## 1.9 POST /wallet/bank-account/deactivate — Deactivate Bank Account

Owner-only. After deactivation, CSP cannot withdraw until a new account is added. [INV-PS-23]

### Request

```jsonc
// POST /wallet/bank-account/deactivate
// Auth: Owner ONLY (INV-PS-24)
{
  "bankAccountId": "BA-20260115-001"
}
```

### Validation Rules

| Gate | Rule | Source | Failure code |
|------|------|--------|-------------|
| Permission | role = OWNER | Constitution §3, INV-PS-24 | `NOT_OWNER` |
| Account exists | bankAccountId exists and is ACTIVE | PS v2.1 §4.8 | `ACCOUNT_NOT_FOUND` |

### Success Response (200)

```jsonc
{
  "bankAccountId": "BA-20260115-001",
  "state": "INACTIVE",
  "reason": "OWNER_DEACTIVATED",        // enum: "OWNER_DEACTIVATED" | "VERIFICATION_FAILED". [PS v2.1 §4.8]
  "withdrawalBlocked": true,             // true — no active bank account. CSP must add new account to withdraw. [INV-PS-23]
  "settlementCycleNote": null            // nullable. If mid-cycle: "Current cycle settlement uses deactivated account." [INV-PS-25]
}
```

### Failure Response (422)

```jsonc
{
  "error": "DEACTIVATION_REJECTED",
  "reason": "NOT_OWNER"
  // enum: "NOT_OWNER" | "ACCOUNT_NOT_FOUND"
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

## 2.3 Withdrawal Blocked Reason Labels (Payment OS v2.1 §4 + Constitution §3)

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.blocked.walletStateNotActive` | Withdrawals paused due to account status | खाते की स्थिति के कारण निकासी रुकी |
| `wallet.blocked.noBankAccount` | Add bank account to withdraw | निकासी के लिए बैंक खाता जोड़ें |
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

## 2.6 Wallet Ledger Entry Type Labels (Payment OS v2.1 §4.4 — Canonical Authoritative Enum)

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
| `deposit.type.depositForfeiture` | Device Write-Off Forfeiture | डिवाइस राइट-ऑफ़ ज़ब्ती |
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

## 2.9 CTA Labels (Module Design §4.1)

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.cta.withdraw` | Withdraw | निकासी करें |
| `wallet.cta.transferToDeposit` | Add to Security | सिक्योरिटी में जोड़ें |
| `wallet.cta.addBankAccount` | Add Bank Account | बैंक खाता जोड़ें |
| `wallet.cta.changeBankAccount` | Change Bank Account | बैंक खाता बदलें |
| `wallet.cta.deactivateBankAccount` | Remove Bank Account | बैंक खाता हटाएं |

## 2.10 Bank Account Labels (Payment OS v2.1 §4.8)

| Key | English | Hindi |
|-----|---------|-------|
| `bank.state.active` | Active | सक्रिय |
| `bank.state.inactive` | Inactive | निष्क्रिय |
| `bank.reason.ownerDeactivated` | Deactivated by owner | म���लिक द्���ारा निष्क्रिय |
| `bank.reason.verificationFailed` | Verification failed | सत्यापन विफल |
| `bank.label.bankName` | Bank Name | बैंक का नाम |
| `bank.label.accountNumber` | Account Number | खाता संख्या |
| `bank.label.ifsc` | IFSC Code | IFSC कोड |
| `bank.label.accountHolder` | Account Holder | खाताधारक |
| `bank.label.settlementCycleWarning` | Changes apply from next settlement cycle | बदलाव अगले निपटान चक्र से लागू होंगे |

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
| INV-SC-02 | When `walletState = ACTIVE` AND active bank account exists, `canWithdraw` may be true (if all other gates pass). When `walletState` is HOLD, FROZEN, SETTLING, or CLOSED, OR no active bank account exists, `canWithdraw` must be false. [PS §4.1 + PS v2.1 §4.5 step 1 + INV-PS-23] |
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
| INV-SC-38 | Both `OWNER` and `ADMIN` can call all GET endpoints. |
| INV-SC-39 | Permission enforcement is server-side. App-side hiding is cosmetic only — server is authoritative. |

## 3.8 Settlement Invariants (Payment OS v2.1 §4.4, §5.1)

| ID | Invariant |
|---|---|
| INV-SC-40 | Settlement cycle status is one of: `OPEN`, `LOCKED`, `SETTLED`. No other value. |
| INV-SC-41 | Once `LOCKED`, settlement amount cannot change. [INV-PS-04, INV-PS-14] |
| INV-SC-42 | Settlement is atomic per-CSP wallet credit. No settlement state machine. [PS v2.1 §4.4 Settlement Atomicity] |
| INV-SC-43 | `reserveBadge` is `PROVISIONAL` when reserve mode = PROVISIONAL. `STRICT` when reserve mode = STRICT. [PS v2.1 §4.4] |
| INV-SC-44 | `postureVerificationStatus` is one of: `VERIFIED`, `UNVERIFIED`. No other value. [CS §3 POSTURE_UNVERIFIED] |

## 3.9 Ledger Entry Invariants (Payment OS v2.1 §4.6, §7.2)

| ID | Invariant |
|---|---|
| INV-SC-45 | `entryId` is globally unique across all wallet ledger entries. |
| INV-SC-46 | Wallet `entryType` is one of the 10 canonical types (PS v2.1 §4.4 authoritative enum): `BASE_PAYOUT`, `BONUS_CREDIT`, `FPV_RELEASED`, `INTERVENTION_CREDIT`, `SETTLEMENT_CORRECTION`, `CARRY_FEE`, `NETBOX_SECURITY_DEDUCTION`, `FPV_DEDUCTION`, `LIABILITY_AUTO_ADJUST`, `WITHDRAWAL`. No other value. |
| INV-SC-47 | Deposit `entryType` is one of: `INITIAL_DEPOSIT`, `DEVICE_ISSUED`, `DEVICE_RETURN_CREDIT`, `DAMAGE_CLAIM`, `LOSS_RECOVERY`, `SECURITY_PAID`, `SECURITY_FROM_WALLET`, `DEPOSIT_FORFEITURE`, `SETTLEMENT_RELEASE`. No other value. [PS v2.1 §7.2 — 9 types. DEPOSIT_FORFEITURE resolves former PC-01.] |
| INV-SC-48 | `direction` is one of: `CREDIT`, `DEBIT`. No other value. |
| INV-SC-49 | In GET responses, all amounts are display-formatted strings. In POST requests, amounts are paise (int64, positive). In error responses, amounts are paise. [Constitution §13 Rule 1] |
| INV-SC-50 | `connectionId` is non-null only for `BASE_PAYOUT` and `BONUS_CREDIT`. Null for all other wallet entry types. |
| INV-SC-51 | `netboxId` is non-null for `CARRY_FEE`, `NETBOX_SECURITY_DEDUCTION` (wallet) and `DEVICE_ISSUED`, `DEVICE_RETURN_CREDIT`, `DAMAGE_CLAIM`, `LOSS_RECOVERY` (deposit). Null otherwise. |
| INV-SC-52 | `conditionRef` is non-null only for deposit entries `DAMAGE_CLAIM` and `LOSS_RECOVERY`. Null otherwise. |
| INV-SC-53 | Every ledger entry is immutable once written. No updates, no deletes. [INV-PAY-04, E1] |

## 3.10 Exit Invariants (Exit OS §4.5, Payment OS v2.1 §4.7)

| ID | Invariant |
|---|---|
| INV-SC-54 | `walletState = SETTLING` is entered only via EXIT_TRIGGER_TRANCHE_1 from Exit OS (S5 entry). If wallet is mid-operation, current operation completes first. [PS v2.1 §4.2] |
| INV-SC-55 | `walletState = CLOSED` is entered only via EXIT_COMPLETED (S6). No other path. |
| INV-SC-56 | CLOSED is terminal. No transition out of CLOSED. |
| INV-SC-57 | In SETTLING state, no withdrawals, no transfers. All CSP actions blocked. |

## 3.11 Bank Account Invariants (Payment OS v2.1 §4.8)

| ID | Invariant |
|---|---|
| INV-SC-61 | At most 1 ACTIVE bank account per CSP at any time. Adding a new account deactivates the previous one. [INV-PS-22] |
| INV-SC-62 | Withdrawal gate requires exactly 1 ACTIVE bank account. No bank account = `NO_BANK_ACCOUNT` rejection. [INV-PS-23] |
| INV-SC-63 | Only `role = OWNER` can add, change, or deactivate bank accounts. Server must reject Admin with `NOT_OWNER`. [INV-PS-24, Constitution §3] |
| INV-SC-64 | Settlement uses the bank account that was ACTIVE at SETTLEMENT_LOCKED time. Mid-cycle changes take effect next cycle. [INV-PS-25] |
| INV-SC-65 | Bank account deactivation reason is one of: `OWNER_DEACTIVATED`, `VERIFICATION_FAILED`. No other value. [PS v2.1 §4.8] |
| INV-SC-66 | Bank account state is one of: `ACTIVE`, `INACTIVE`. No other value. [PS v2.1 §4.8] |
| INV-SC-67 | `hasBankAccount` is true if and only if exactly 1 bank account with `state = ACTIVE` exists. |

## 3.12 Display Formatting Invariants

| ID | Invariant |
|---|---|
| INV-SC-58 | All timestamps are ISO 8601 with timezone (+05:30). App renders in local format. |
| INV-SC-59 | All enum values are UPPER_SNAKE_CASE. App maps to label keys for display. Never renders raw enum. |
| INV-SC-60 | Nullable fields are explicitly null in JSON (not absent). App must handle null for every nullable field. |

---

# SECTION 4 — BEHAVIORAL ASSERTIONS

Compiled from Wallet Module Template v1.2 §1, §3.2, §3.3, §3.4, §3.5, §6, §8.

---

## 4.1 Active States

### ACTIVE — Initiate Withdrawal

```
State: ACTIVE (wallet state)

System intent:
  CSP can see withdrawable amount and take withdrawal action when eligible,
  achieving cash flow control and financial trust.
  [Module Template §1.2]

Expected behavior:
  CSP opens wallet, sees AVAILABLE_BALANCE, checks withdrawal eligibility
  (do I have a bank account? is it a withdrawal day? is balance > 0? am I Owner?),
  and initiates withdrawal. Result is immediate — COMPLETED or FAILED.
  [Module Template §3.2 + PS v2.1 §4.5: atomic, no intermediate state + §4.8: bank account gate]

Time constraint:
  Next settlement date, next withdrawal day, remaining withdrawals today
  visible on card. CSP sees all timing info within 2 seconds of opening wallet.
  [Module Template §3.4 + §8 Q1: "within 2 seconds"]

Allowed deviations:
  - CSP checks balance but does NOT withdraw (information-only visit). Valid.
  - CSP initiates cross-ledger transfer instead. Valid alternate action in ACTIVE state.
  - CSP adds/changes bank account before withdrawing. Valid prerequisite action.
  [Module Template §3.2: withdrawal, transfer, and bank account management allowed in ACTIVE]

Failure signals:
  - CSP attempts withdrawal without bank account → CONFUSION (NO_BANK_ACCOUNT not visible or "add account" CTA unclear)
  - CSP attempts withdrawal on non-withdrawal day → CONFUSION (schedule not visible)
  - CSP attempts withdrawal as Admin → CONFUSION (permission not communicated)
  - CSP attempts withdrawal exceeding AVAILABLE_BALANCE → INCORRECT (confused with WALLET_BALANCE)
  - CSP attempts withdrawal during settlement batch → CONFUSION (SETTLEMENT_PROCESSING reason not clear)
  - CSP calls ops asking "when can I withdraw?" → DELAY (schedule info not visible)
  [Module Template §3.3 + §6: Invisible, Incorrect, Misrouted, Blocked by timing + PS v2.1 §4.8]

Structural consequence:
  If CSP does not act: balance accumulates. Liability auto-adjusts. Settlement
  happens on schedule. If withdrawal attempted during settlement batch,
  WITHDRAWAL_DELAYED_BY_SETTLEMENT returned — CSP retries. No negative
  consequence for inaction.
  [Module Template §3.3: ACTIVE consequence]

Acceptance test:
  CSP can answer "कितना निकाल सकता हूँ और कब?" within 2 seconds of opening
  wallet, without calling ops or navigating to another screen.
  [Module Template §8 Q1]
```

### ACTIVE — Cross-Ledger Transfer

```
State: ACTIVE (wallet state)

System intent:
  CSP can transfer wallet balance to security deposit pool for additional
  device issuance.
  [Module Template §1.2 + §4.1]

Expected behavior:
  CSP navigates to deposit screen, initiates transfer of specified amount
  from wallet to deposit pool. Owner or Admin can perform. Amount must not
  exceed AVAILABLE_BALANCE (respects settlement reservation).
  [Module Template §3.2 + PS v2.1 §4.6 INV-PS-20]

Time constraint:
  Transfer is atomic — immediate confirmation or rejection.

Allowed deviations:
  None. One path: enter amount, confirm, done.

Failure signals:
  - CSP attempts transfer when wallet state != ACTIVE → CONFUSION
  - CSP attempts transfer exceeding AVAILABLE_BALANCE → INCORRECT
  [Module Template §6: Incorrect]

Structural consequence:
  If CSP does not transfer: no consequence. Optional action.
  [Module Template §3.3: ACTIVE, "no negative consequence"]

Acceptance test:
  CSP can complete wallet-to-deposit transfer in one action, seeing both
  balances update immediately.
  [Module Template §8 Q4]
```

### ACTIVE — Bank Account Management

```
State: ACTIVE (wallet state)

System intent:
  CSP can add, change, or deactivate bank account to enable withdrawal
  routing. Prerequisite for withdrawal action.
  [Module Template §4.1 + PS v2.1 §4.8]

Expected behavior:
  CSP navigates to bank account section, adds or changes bank account
  details. Verification must pass before account becomes ACTIVE. Adding
  a new account deactivates the previous one. Owner only — Admin cannot
  modify.
  [Module Template §4.1 + PS v2.1 §4.8 + INV-PS-22/24]

Time constraint:
  Verification result should be immediate or near-immediate. Settlement-cycle
  binding warning shown if mid-cycle change.

Allowed deviations:
  - CSP deactivates bank account without adding a new one. Valid. Withdrawal
    will be blocked (NO_BANK_ACCOUNT) until a new account is added.
  [Module Template §4.1: deactivate is an allowed action]

Failure signals:
  - Admin attempts to modify bank account → CONFUSION (permission not communicated)
  - CSP doesn't understand settlement-cycle binding → CONFUSION (warning not clear)
  - CSP deactivates account and doesn't realize withdrawal is blocked → INVISIBLE
  [PS v2.1 §4.8 + INV-PS-24/25]

Structural consequence:
  If CSP does not add a bank account: withdrawal remains blocked (NO_BANK_ACCOUNT).
  No other consequence — balance accumulates, settlement proceeds normally.
  [PS v2.1 §4.8: bank account is prerequisite for withdrawal only]

Acceptance test:
  CSP can add a bank account and see it verified without calling ops.
  CSP understands that mid-cycle changes take effect next cycle.
  [PS v2.1 §4.8 + INV-PS-25]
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
  [Module Template §3.5 + Surface Contract: walletStateReason = FINANCIAL_HOLD]

Time constraint:
  Comprehension ≤ 3 seconds. Reason line visible without navigating.

Failure signals:
  - CSP taps where withdraw CTA would be → CONFUSION (CTA absent, not disabled)
  - CSP contacts support asking "why can't I withdraw?" → reason line unclear
  - CSP doesn't notice balance is still accumulating → INVISIBLE
  [Module Template §3.5 + §6 Stuck: "Wallet in HOLD — CSP doesn't understand why"]

Structural consequence:
  Balance accumulates but not withdrawable. If posture changes to
  FULL/BONUS_SUSPENDED → ACTIVE. If posture changes to PAYOUT_FROZEN → FROZEN.
  [Module Template §3.3: HOLD consequence]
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
  [Module Template §3.5 + Surface Contract: walletStateReason = PAYOUT_FROZEN]

Time constraint:
  Comprehension ≤ 3 seconds.

Failure signals:
  - CSP taps where withdraw CTA would be → CONFUSION
  - CSP contacts support asking "why is everything frozen?" → reason line unclear
  - CSP doesn't understand difference between HOLD and FROZEN → CONFUSION
  [Module Template §3.5 FROZEN: "Payout frozen" + §3.3: "Withdrawals remain blocked".
  Note: §6 Stuck row does not explicitly mention FROZEN — derived from §3.3 + §3.5.]

Structural consequence:
  Balance accumulates. Withdrawals blocked. If posture returns to
  FULL/BONUS_SUSPENDED → ACTIVE. If posture changes to FINANCIAL_HOLD → HOLD.
  If exit triggered → SETTLING.
  [Module Template §3.3: FROZEN consequence — v2.1 posture mapping]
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
  final dues. No action possible.
  [Module Template §3.5 + PS v2.1 §4.2: SETTLING is irreversible]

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
  CSP sees confirmation with amount and timestamp. Balance already updated
  (atomic — no delay between debit and confirmation).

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
  [Module Template §6: Delayed = "Doesn't know withdrawal was rejected"]
```

---

## 4.4 Determinism Test

| State | One correct outcome? | Status |
|---|---|---|
| ACTIVE (withdrawal) | One intent, one path. Gates may block — deterministic single reason. | ✅ Deterministic |
| ACTIVE (transfer) | One intent, one path. | ✅ Deterministic |
| ACTIVE (bank account) | One intent, one path. Owner only. | ✅ Deterministic |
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
| DQ-01 | Settlement line-item breakdown on home? | Module Template §7 (Non-Scope) | **No.** Total on `/wallet`. Line items in `/wallet/earnings`. |
| DQ-02 | Liability type breakdown on home? | Module Template §7 (Non-Scope) | **No.** Total on home. Breakdown in drill-down. |
| DQ-03 | Deposit cashStatus visible to CSP? | Module Template §2.3 / PS visibility rules | **No.** Internal only. CSP sees reserveBadge. |
| DQ-05 | Exact P175/P193/P194 values? | Module Template §2.2: parameters are runtime config | **Not a contract question.** Contract defines field shapes. |
| DQ-06 | Withdrawal failure reasons beyond BANKING_FAILURE? | PS v2.1 §4.5: atomic model has single failure cause | **No.** Bank failure is the only failure in atomic model. Pre-execution gate failures (NOT_OWNER etc.) are validation rejections, not withdrawal failures. |

### Open (requires founder decision)

| ID | Question | Context | Decision |
|---|---|---|---|
| DQ-04 | Should `GET /wallet/earnings` support filtering by `entryType`? | Not in any OS spec or module template. | **No filter in v1. Group by cycle.** (Founder decision: 2026-04-05) |

---

## PENDING CONFIRMATIONS

| ID | Status | Item | Resolution |
|---|---|---|---|
| PC-01 | **RESOLVED (v2.1)** | WRITE_OFF deposit entry type | PS v2.1 §7.2 adds `DEPOSIT_FORFEITURE` as named entry type for device write-off forfeiture (ASSET_LIABILITY_SETTLED). Not mapped to LOSS_RECOVERY. |
| PC-02 | **RESOLVED (v2.1)** | Wallet ledger entry type names | PS v2.1 §4.4 provides canonical authoritative enum: 10 entry types. `INTERVENTION_SUPPORT` → `INTERVENTION_CREDIT`. `SETTLEMENT_CORRECTION` and `WITHDRAWAL` added. All names are now OS-authoritative. |

No open pending confirmations.

---

*Wallet Surface Contract v2.1 | April 6, 2026*
*Source: Payment OS v2.1, Compensation OS v1.9, Asset Custody OS v1.5, Exit OS v1.7, Constitution v2.1 §3 + §13*
*67 invariants. 9 states asserted. All ✅ Deterministic. 0 pending confirmations (PC-01/PC-02 resolved by v2.1). 1 open DQ (resolved by founder).*
*v2.0→v2.1: Bank account entity (§4.8: 3 endpoints, 7 invariants, 1 behavioral assertion). Canonical wallet entry types (10, authoritative). DEPOSIT_FORFEITURE added. NO_BANK_ACCOUNT withdrawal gate. PC-01 + PC-02 resolved.*
