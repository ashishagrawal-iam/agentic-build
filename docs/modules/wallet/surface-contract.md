# WALLET SURFACE CONTRACT

**Module:** Wallet (All 6 Screens)
**Generated:** 2026-04-05
**Version:** v1.2
**Source:** Wallet Module Design v1.0 + Payment OS v1.8 + Compensation OS v1.9 + Asset Custody OS v1.5 + Exit OS v1.7 + Constitution v2.1 §3 + §13
**Rule:** This contract is the ONLY document both backend and UX build against. If it's not here, neither side builds it.

---

# SECTION 1 — RESPONSE JSON

---

## 1.1 GET /wallet — Wallet Home

Returns wallet overview: balances, state, eligibility, settlement schedule.

```jsonc
// GET /wallet
// Auth: Owner OR Admin (both can view — Constitution §3)
{
  // === Balances (Payment OS §4.4) ===
  // GET responses use display-formatted strings. Server owns formatting. App renders as-is.
  // Constitution §13 Rule 1: no business logic in app. Currency formatting is business logic.
  "walletBalance": "₹184.50",          // display-formatted. WALLET_BALANCE. Total ledger balance. [PS §4.4]
  "reservedForSettlement": "₹32.00",   // display-formatted. RESERVED_FOR_SETTLEMENT. Earmarked amount. [PS §4.4]
  "availableBalance": "₹152.50",       // display-formatted. AVAILABLE_BALANCE = walletBalance - reservedForSettlement. Derived. [PS §4.4]
  "pendingLiability": "₹8.00",         // display-formatted. Total outstanding liability. Separate ledger. [PS §5.2]

  // === Wallet State (Payment OS §4.1) ===
  "walletState": "ACTIVE",
  // enum: "ACTIVE" | "HOLD" | "FROZEN" | "SETTLING" | "CLOSED"
  // [PS §4.1] — follows Compensation posture. Payment OS never independently changes this.

  "walletStateReason": null,
  // nullable. Populated when walletState != ACTIVE. Uses exact OS trigger terms.
  // Values: "FINANCIAL_HOLD" (HOLD) | "PAYOUT_FROZEN" (FROZEN) | "EXIT_TRIGGERED" (SETTLING) | "EXIT_COMPLETED" (CLOSED)
  // Sources: HOLD/FROZEN → Compensation OS §3 posture terms. SETTLING/CLOSED → Exit OS lifecycle terms.
  // Rationale: SETTLING and CLOSED both map to COMP_STATE_SETTLED — Compensation OS can't distinguish them.
  //   The distinction comes from Exit OS (S5 entry vs S6 complete). Use Exit OS terms for both.

  // === Settlement (Payment OS §5.1) ===
  "settlement": {
    "cadence": "TWICE_WEEKLY",          // [PS §5.1] — system-defined, non-configurable
    "nextSettlementDate": "2026-04-07T23:00:00+05:30",  // ISO 8601. [PS §5.1]
    "lastSettlement": {
      "amount": "₹124.00",             // display-formatted. [PS Appendix A Level 1]
      "date": "2026-04-03T23:00:00+05:30",
      "status": "COMPLETED"             // enum: "COMPLETED" | "PROCESSING" | "FAILED"
    },
    "reserveMode": "PROVISIONAL",       // enum: "PROVISIONAL" | "STRICT". v1 = PROVISIONAL only. [PS §4.4]
    "reserveBadge": "PROVISIONAL"        // display. enum: "PROVISIONAL" | "COMMITTED". [PS §4.4 Visibility/RMS]
  },

  // === Withdrawal Eligibility (Payment OS §4 Withdrawal Window) ===
  "withdrawalEligibility": {
    "canWithdraw": true,                // derived gate: walletState=ACTIVE AND isWithdrawalDay AND availableBalance>0 AND remainingToday>0 AND isOwner
    "isWithdrawalDay": true,            // today ∈ P175 (P_PA_WITHDRAWAL_DAYS). [PS §4 v1.7]
    "nextWithdrawalDay": "2026-04-07",  // ISO date. null if today is withdrawal day. [PS §4 v1.7 CSP visibility]
    "withdrawalsToday": 1,              // count of withdrawals initiated today. [PS §4 P176]
    "maxWithdrawalsPerDay": 3,          // P176 (P_PA_MAX_WITHDRAWALS_PER_DAY). [PS §4 v1.7]
    "remainingToday": 2,                // maxWithdrawalsPerDay - withdrawalsToday. Derived.
    "minimumWithdrawal": "₹0",          // display-formatted. Rs.0 — any positive balance withdrawable. [PS §5.1]
    "blockedReason": null               // nullable. Populated when canWithdraw=false.
    // enum: "WALLET_STATE_NOT_ACTIVE" | "NOT_WITHDRAWAL_DAY" | "INSUFFICIENT_BALANCE" | "DAILY_LIMIT_REACHED" | "NOT_OWNER" | "SETTLEMENT_PROCESSING"
    // [PS §4 v1.7 + Constitution §3]
  },

  // compensationPosture: REMOVED in v1.1. Wallet shows wallet truth, not compensation truth.
  // walletStateReason already explains WHY wallet is in a given state using exact OS posture terms.
  // Raw COMP_STATE_* values belong on Earnings screen (M2), not Wallet Home.

  // depositPool: REMOVED in v1.1. Wallet Home is a decision surface ("withdraw or not").
  // Deposit info belongs in GET /wallet/deposit (Screen 4). Visual Spec v1.2 Screen 1 does not show deposit.

  // === Active Withdrawals (Payment OS §4.5) ===
  "activeWithdrawals": [
    // Only withdrawals in INITIATED state. Empty array if none.
    {
      "withdrawalId": "WD-20260405-001",
      "amount": "₹50.00",              // display-formatted
      "status": "INITIATED",            // enum: "INITIATED" | "COMPLETED" | "FAILED". [PS §4.5]
      "initiatedAt": "2026-04-05T10:30:00+05:30",
      "timeoutAt": "2026-04-06T10:30:00+05:30"  // P192 = 24hrs from initiation. [PS §4.5]
    }
  ],

  // === Permission Context (Constitution §3) ===
  "permissions": {
    "canWithdraw": true,                // true only for Owner. Admin = false. [Constitution §3]
    "canTransferToDeposit": true,       // true for Owner + Admin. [Constitution §3: Admin can add money]
    "role": "OWNER"                     // enum: "OWNER" | "ADMIN". [Constitution §3]
  }
}
```

**Design questions:**
- **DQ-01:** Should `settlement.lastSettlement` include line-item breakdown or just total? Payment OS Appendix A says "Amount with date" (L1), line items are L2 drill-down. → Recommend total here, line items in `/wallet/earnings`.
- **DQ-02:** Should `pendingLiability` show breakdown by type (carry fee overflow vs damage excess) on the home screen? [PS §5.2 lists types]. → Recommend total here, breakdown in drill-down.

---

## 1.2 GET /wallet/earnings — Earnings & Transaction History

Returns wallet ledger entries grouped by settlement cycle.

```jsonc
// GET /wallet/earnings?cycle=current | GET /wallet/earnings?from=2026-03-01&to=2026-03-31
// Auth: Owner OR Admin (both can view — Constitution §3)
// No entryType filter in v1. Grouped by cycle. (DQ-04 resolved: founder decision 2026-04-05)
{
  "cycle": {
    "id": "SC-2026-W14-A",             // settlement cycle ID
    "startDate": "2026-04-01",
    "endDate": "2026-04-03",
    "status": "LOCKED",                 // enum: "OPEN" | "LOCKED" | "SETTLED"
    // OPEN = current, still accumulating. LOCKED = SETTLEMENT_LOCKED fired. SETTLED = disbursed. [PS §4.4]
    "postureVerificationStatus": "VERIFIED"  // enum: "VERIFIED" | "UNVERIFIED". [CS §3 POSTURE_UNVERIFIED]
  },

  "summary": {
    "totalCredits": "₹156.00",         // display-formatted. Sum of all credits in cycle.
    "totalDebits": "₹32.00",           // display-formatted. Sum of all debits in cycle.
    "netAmount": "₹124.00"             // display-formatted. credits - debits.
  },

  "entries": [
    // === Credit entry: Base payout (Compensation OS → Payment OS) ===
    {
      "entryId": "ENT-20260402-0001",
      "entryType": "BASE_PAYOUT",
      // enum (credits): "BASE_PAYOUT" | "BONUS_CREDIT" | "FPV_RELEASED" | "INTERVENTION_SUPPORT"
      // enum (debits): "CARRY_FEE" | "NETBOX_SECURITY_DEDUCTION" | "FPV_DEDUCTION" | "LIABILITY_AUTO_ADJUST"
      // [PS §4.6, PS Appendix B]
      "amount": "₹3.00",                // display-formatted. C01 = ₹300 per recharge. [CS §4 C01]
      "direction": "CREDIT",            // enum: "CREDIT" | "DEBIT"
      "timestamp": "2026-04-02T14:30:00+05:30",
      "sourceRef": "RCHG-20260402-042", // reference to triggering event (recharge ID, netbox ID, etc.)
      "description": null,              // nullable. Server-sent display string for special entries.
      "connectionId": "CONN-1042",      // nullable. Present for per-connection entries (BASE_PAYOUT, BONUS_CREDIT).
      "netboxId": null,                 // nullable. Present for device-related entries (CARRY_FEE, NETBOX_SECURITY_DEDUCTION).
      "cycleId": "SC-2026-W14-A"
    },
    // === Debit entry: Carry fee (Asset Custody OS → Compensation OS → Payment OS) ===
    {
      "entryId": "ENT-20260402-0087",
      "entryType": "CARRY_FEE",
      "amount": "₹0.50",                // display-formatted. C04 per day per idle device. [CS §4 C04]
      "direction": "DEBIT",
      "timestamp": "2026-04-02T23:00:00+05:30",
      "sourceRef": "NB-0034",
      "description": null,
      "connectionId": null,
      "netboxId": "NB-0034",            // idle device. [ACS §4.2 IDLE state]
      "cycleId": "SC-2026-W14-A"
    },
    // === Debit entry: Liability auto-adjust (Payment OS internal) ===
    {
      "entryId": "ENT-20260402-0090",
      "entryType": "LIABILITY_AUTO_ADJUST",
      "amount": "₹8.00",                // display-formatted. 100% of incoming credit until liability=0. [PS §5.2]
      "direction": "DEBIT",
      "timestamp": "2026-04-02T23:00:00+05:30",
      "sourceRef": "LIA-20260401-001",
      "description": null,
      "connectionId": null,
      "netboxId": null,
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

Returns deposit pool balance and deposit ledger entries.

```jsonc
// GET /wallet/deposit
// Auth: Owner OR Admin (both can view — Constitution §3)
{
  "balance": "₹180.00",                // display-formatted. current_ledger_balance. [PS §7.2]
  "creditedBalance": "₹200.00",        // display-formatted. Total credits historically. [PS §7.2 payload]
  "claimedBalance": "₹20.00",          // display-formatted. Total debits (claims) historically. [PS §7.2 payload]
  "devicesIssued": 78,
  "devicesReturned": 3,
  "devicesPending": 0,

  // === Transfer eligibility (Payment OS §4.6) ===
  "canTransferFromWallet": true,        // walletState=ACTIVE AND role=OWNER|ADMIN. [PS §4.6 + Constitution §3]
  "transferBlockedReason": null,        // nullable. enum: "WALLET_STATE_NOT_ACTIVE" | null
  // [PS §4.6: transfer blocked in HOLD, FROZEN, SETTLING, CLOSED states]

  "entries": [
    {
      "entryId": "DEP-20260101-001",
      "entryType": "INITIAL_DEPOSIT",
      // enum: "INITIAL_DEPOSIT" | "DEVICE_ISSUED" | "DEVICE_RETURN_CREDIT" | "DAMAGE_CLAIM" | "LOSS_RECOVERY" | "SECURITY_PAID" | "SECURITY_FROM_WALLET" | "SETTLEMENT_RELEASE"
      // [PS §7.2]
      // PENDING_CONFIRMATION: device write-off deposit forfeiture (ASSET_LIABILITY_SETTLED) has no named entry type in PS §7.2. Build spec must confirm.
      "amount": "₹200.00",              // display-formatted. Rs.20,000 onboarding deposit. [PS §7.2]
      "direction": "CREDIT",            // enum: "CREDIT" | "DEBIT"
      "timestamp": "2026-01-15T10:00:00+05:30",
      "netboxId": null,                 // nullable. Present for device-specific entries (DEVICE_ISSUED, DEVICE_RETURN_CREDIT, DAMAGE_CLAIM, LOSS_RECOVERY).
      "conditionRef": null,             // nullable. Present for DAMAGE_CLAIM, LOSS_RECOVERY. [PS §7.2 payload]
      // cashStatus: INTERNAL ONLY — not exposed to CSP per Module §2.3. CSP sees reserveBadge (PROVISIONAL/COMMITTED).
      "runningBalance": "₹200.00",      // display-formatted. Balance after this entry.
      "correctionRef": null             // nullable. References correction if this is an adjustment. [PS §7.2 payload]
    },
    {
      "entryId": "DEP-20260320-014",
      "entryType": "DAMAGE_CLAIM",
      "amount": 2000,
      "direction": "DEBIT",
      "timestamp": "2026-03-20T16:45:00+05:30",
      "netboxId": "NB-0012",
      "conditionRef": "COND-20260320-001",  // references Asset Custody OS condition classification
      // cashStatus: INTERNAL ONLY — not exposed to CSP.
      "runningBalance": "₹180.00",
      "correctionRef": null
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

Owner-only action. Passes 4-gate validation.

### Request

```jsonc
// POST /wallet/withdraw
// Auth: Owner ONLY (Constitution §3: Admin cannot take money OUT)
{
  "amount": 10000                       // paise (int64). POST requests use paise. Must be > 0 and <= availableBalance. [PS §4 withdrawal gate]
}
```

### Validation Rules (all server-enforced)

| Gate | Rule | Source | Failure code |
|------|------|--------|-------------|
| Permission | role = OWNER | Constitution §3 | `NOT_OWNER` |
| Wallet state | walletState = ACTIVE | PS §4 v1.7 | `WALLET_STATE_NOT_ACTIVE` |
| Withdrawal day | today ∈ P175 | PS §4 v1.7 (P175) | `NOT_WITHDRAWAL_DAY` |
| Balance | amount <= availableBalance | PS §4.4 | `INSUFFICIENT_BALANCE` |
| Daily cap | withdrawalsToday < P176 | PS §4 v1.7 (P176) | `DAILY_LIMIT_REACHED` |
| Amount positive | amount > 0 | PS §5.1 | `INVALID_AMOUNT` |
| Settlement not processing | settlement batch complete | PS §4 v1.7 ordering rule | `SETTLEMENT_PROCESSING` |

### Success Response (201)

```jsonc
{
  "withdrawalId": "WD-20260405-002",
  "amount": "₹100.00",                 // display-formatted (success response is a GET-like read)
  "status": "INITIATED",               // [PS §4.5]
  "initiatedAt": "2026-04-05T11:00:00+05:30",
  "timeoutAt": "2026-04-06T11:00:00+05:30",   // P192 = 24hrs. [PS §4.5]
  "walletBalanceBefore": "₹184.50",    // display-formatted. [PS §4.5 WITHDRAWAL_INITIATED payload]
  "availableBalanceAfter": "₹52.50",   // display-formatted. [PS §4.5 WITHDRAWAL_INITIATED payload]
  "remainingWithdrawalsToday": 1
}
```

### Failure Response (422)

```jsonc
{
  "error": "WITHDRAWAL_REJECTED",
  "reason": "NOT_WITHDRAWAL_DAY",
  // enum: "NOT_OWNER" | "WALLET_STATE_NOT_ACTIVE" | "NOT_WITHDRAWAL_DAY" | "INSUFFICIENT_BALANCE" | "DAILY_LIMIT_REACHED" | "INVALID_AMOUNT" | "SETTLEMENT_PROCESSING"
  "nextWithdrawalDay": "2026-04-07",    // nullable. Present when reason = NOT_WITHDRAWAL_DAY.
  "availableBalance": 15250             // paise (int64). Error responses use paise for computation context.
}
```

---

## 1.5 GET /wallet/withdrawals — Withdrawal History

Returns all withdrawal lifecycle records.

```jsonc
// GET /wallet/withdrawals?status=all | GET /wallet/withdrawals?status=INITIATED
// Auth: Owner OR Admin (both can view — Constitution §3)
{
  "withdrawals": [
    {
      "withdrawalId": "WD-20260405-001",
      "amount": "₹50.00",              // display-formatted
      "status": "COMPLETED",
      // enum: "INITIATED" | "COMPLETED" | "FAILED"
      // [PS §4.5]
      "initiatedAt": "2026-04-05T10:30:00+05:30",
      "completedAt": "2026-04-05T14:00:00+05:30",  // nullable. Present when COMPLETED.
      "failedAt": null,                 // nullable. Present when FAILED.
      "failureReason": null,            // nullable. Present when FAILED.
      // enum: "BANKING_FAILURE" | "TIMEOUT" | "FREEZE_INTERVENED"
      // [PS §4.5]
      "walletBalanceAfter": "₹134.50"   // display-formatted. [PS §4.5 WITHDRAWAL_COMPLETED payload]
    },
    {
      "withdrawalId": "WD-20260401-003",
      "amount": "₹80.00",
      "status": "FAILED",
      "initiatedAt": "2026-04-01T09:00:00+05:30",
      "completedAt": null,
      "failedAt": "2026-04-02T09:00:00+05:30",  // P192 timeout
      "failureReason": "TIMEOUT",
      "walletBalanceAfter": "₹162.00"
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

Owner or Admin can transfer wallet balance to deposit pool.

### Request

```jsonc
// POST /wallet/deposit/transfer
// Auth: Owner OR Admin (Constitution §3: Admin can add money IN)
{
  "amount": 2000                        // paise (int64). POST requests use paise. Must be > 0. Must not cause wallet balance < 0. [PS §4.6 + INV-PAY-02]
}
```

### Validation Rules

| Gate | Rule | Source | Failure code |
|------|------|--------|-------------|
| Permission | role = OWNER or ADMIN | Constitution §3 | `NOT_AUTHORIZED` |
| Wallet state | walletState = ACTIVE | PS §4.6 | `WALLET_STATE_NOT_ACTIVE` |
| Balance | amount <= walletBalance (INV-PAY-02) | PS §4.6 | `INSUFFICIENT_BALANCE` |
| Amount positive | amount > 0 | PS §4.6 | `INVALID_AMOUNT` |

### Success Response (200)

```jsonc
{
  "correlationId": "XFR-20260405-001",  // shared across both ledger entries. [PS §4.6]
  "walletDebit": {
    "entryType": "NETBOX_SECURITY_DEDUCTION",  // [PS §4.6]
    "amount": "₹20.00",                       // display-formatted
    "walletBalanceAfter": "₹164.50"
  },
  "depositCredit": {
    "entryType": "SECURITY_FROM_WALLET",       // [PS §4.6]
    "amount": "₹20.00",                       // display-formatted
    "depositBalanceAfter": "₹200.00"
  }
}
```

### Failure Response (422)

```jsonc
{
  "error": "TRANSFER_REJECTED",
  "reason": "WALLET_STATE_NOT_ACTIVE",
  // enum: "NOT_AUTHORIZED" | "WALLET_STATE_NOT_ACTIVE" | "INSUFFICIENT_BALANCE" | "INVALID_AMOUNT"
  "walletBalance": 18450               // paise (int64). Error responses use paise for computation context.
}
```

---

# SECTION 2 — LABEL KEY REGISTRY

Every key the server may return and frontend may render. Hindi + English. No key outside this list.

---

## 2.1 Wallet State Labels (Payment OS §4.1)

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

## 2.3 Withdrawal Blocked Reason Labels (Payment OS §4 + Constitution §3)

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.blocked.walletStateNotActive` | Withdrawals paused due to account status | खाते की स्थिति के कारण निकासी रुकी |
| `wallet.blocked.notWithdrawalDay` | Today is not a withdrawal day | आज निकासी का दिन नहीं है |
| `wallet.blocked.insufficientBalance` | Insufficient balance | अपर्याप्त शेष राशि |
| `wallet.blocked.dailyLimitReached` | Daily withdrawal limit reached | दैनिक निकासी सीमा पूरी |
| `wallet.blocked.notOwner` | Only owner can withdraw | केवल मालिक ही निकासी कर सकते हैं |
| `wallet.blocked.settlementProcessing` | Settlement in progress — please wait | निपटान चल रहा है — कृपया प्रतीक्षा करें |

## 2.4 Withdrawal Status Labels (Payment OS §4.5)

| Key | English | Hindi |
|-----|---------|-------|
| `withdrawal.status.initiated` | Processing | प्रक्रिया में |
| `withdrawal.status.completed` | Completed | पूर्ण |
| `withdrawal.status.failed` | Failed | विफल |

## 2.5 Withdrawal Failure Reason Labels (Payment OS §4.5)

| Key | English | Hindi |
|-----|---------|-------|
| `withdrawal.failure.bankingFailure` | Bank transfer failed | बैंक ट्रांसफ़र विफल |
| `withdrawal.failure.timeout` | Processing timed out — amount refunded | समय सीमा पार — राशि वापस |
| `withdrawal.failure.freezeIntervened` | Account status changed — amount refunded | खाते की स्थिति बदली — राशि वापस |

## 2.6 Wallet Ledger Entry Type Labels (Payment OS §4.6, Appendix B)

| Key | English | Hindi |
|-----|---------|-------|
| `txn.type.basePayout` | Recharge Earning | रिचार्ज कमाई |
| `txn.type.bonusCredit` | Bonus | बोनस |
| `txn.type.carryFee` | Idle Device Fee | खाली डिवाइस शुल्क |
| `txn.type.netboxSecurityDeduction` | Security Deposit Transfer | सिक्योरिटी जमा ट्रांसफ़र |
| `txn.type.fpvDeduction` | Investigation Deduction | जांच कटौती |
| `txn.type.fpvReleased` | Investigation Reversal | जांच कटौती वापसी |
| `txn.type.liabilityAutoAdjust` | Liability Adjustment | देनदारी समायोजन |
| `txn.type.interventionSupport` | Recovery Support | रिकवरी सहायता |

## 2.7 Deposit Ledger Entry Type Labels (Payment OS §7.2)

| Key | English | Hindi |
|-----|---------|-------|
| `deposit.type.initialDeposit` | Initial Security Deposit | प्रारंभिक सिक्योरिटी जमा |
| `deposit.type.deviceIssued` | Device Issued | डिवाइस जारी |
| `deposit.type.deviceReturnCredit` | Device Return Credit | डिवाइस वापसी क्रेडिट |
| `deposit.type.damageClaim` | Damage Claim | क्षति दावा |
| `deposit.type.lossRecovery` | Loss Recovery | हानि वसूली |
| `deposit.type.securityPaid` | Security Deposit Payment | सिक्योरिटी जमा भुगतान |
| `deposit.type.securityFromWallet` | Transfer from Wallet | वॉलेट से ट्रांसफ़र |
| `deposit.type.settlementRelease` | Exit Settlement Release | निकास निपटान रिलीज़ |

## 2.8 Settlement Labels (Payment OS §4.4, §5.1)

| Key | English | Hindi |
|-----|---------|-------|
| `settlement.status.open` | Accumulating | जमा हो रहा है |
| `settlement.status.locked` | Locked — amount final | लॉक — राशि पक्की |
| `settlement.status.settled` | Settled | निपटाया गया |
| `settlement.badge.provisional` | Provisional | अनंतिम |
| `settlement.badge.committed` | Committed | पक्का |
| `settlement.posture.verified` | Verified | सत्यापित |
| `settlement.posture.unverified` | Pending Verification | सत्यापन लंबित |

## 2.9 Compensation Posture Labels

**REMOVED in v1.1** — `compensationPosture` removed from GET /wallet. Wallet shows wallet truth via `walletStateReason` (exact OS terms). Raw COMP_STATE_* values belong on Earnings screen (M2).

## 2.10 CTA Labels (Module Design §4.1)

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.cta.withdraw` | Withdraw | निकासी करें |
| `wallet.cta.transferToDeposit` | Add to Security | सिक्योरिटी में जोड़ें |

## 2.11 Navigation / UI Labels

| Key | English | Hindi |
|-----|---------|-------|
| `wallet.nav.home` | Wallet | वॉलेट |
| `wallet.nav.earnings` | Earnings | कमाई |
| `wallet.nav.deposit` | Security Deposit | सिक्योरिटी जमा |
| `wallet.nav.withdrawals` | Withdrawals | निकासी |
| `wallet.label.walletBalance` | Total Balance | कुल शेष |
| `wallet.label.availableBalance` | Withdrawable | निकालने योग्य |
| `wallet.label.reserved` | Reserved for Settlement | निपटान के लिए आरक्षित |
| `wallet.label.liability` | Pending Dues | बकाया देनदारी |
| `wallet.label.depositBalance` | Deposit Balance | जमा शेष |
| `wallet.label.nextSettlement` | Next Settlement | अगला निपटान |
| `wallet.label.lastSettlement` | Last Settlement | पिछला निपटान |
| `wallet.label.nextWithdrawalDay` | Next Withdrawal Day | अगला निकासी दिन |
| `wallet.label.remainingToday` | Remaining Today | आज बाकी |

## 2.12 Deposit Cash Status Labels

**REMOVED** — `cashStatus` is internal-only per Module §2.3. Not exposed to CSP. CSP sees `reserveBadge` (PROVISIONAL/COMMITTED) on settlement, not per-deposit-entry cash status.

---

# SECTION 3 — INVARIANTS

One-line testable assertions. Binary pass/fail.

---

## 3.1 State Invariants (Payment OS §4.1)

| ID | Invariant |
|---|---|
| INV-SC-01 | `walletState` is always one of: `ACTIVE`, `HOLD`, `FROZEN`, `SETTLING`, `CLOSED`. No other value permitted. |
| INV-SC-02 | When `walletState = ACTIVE`, `withdrawalEligibility.canWithdraw` may be true (if all other gates pass). When `walletState` is HOLD, FROZEN, SETTLING, or CLOSED, `canWithdraw` must be false. Only ACTIVE allows withdrawal. [PS §4.1: HOLD = "Withdrawals blocked"; PS §4 Withdrawal Window: only "wallet state = ACTIVE" permits withdrawal.] |
| INV-SC-03 | `walletState` follows Compensation posture (HOLD, FROZEN) or Exit OS lifecycle (SETTLING, CLOSED) — server never independently sets walletState. |
| INV-SC-04 | When `walletState = HOLD`, `walletStateReason` must be `FINANCIAL_HOLD`. [Compensation OS §3: COMP_STATE_FINANCIAL_HOLD] |
| INV-SC-05 | When `walletState = FROZEN`, `walletStateReason` must be `PAYOUT_FROZEN`. [Compensation OS §3: COMP_STATE_PAYOUT_FROZEN] |
| INV-SC-06 | When `walletState = SETTLING`, `walletStateReason` must be `EXIT_TRIGGERED`. [Exit OS: S5 entry] |
| INV-SC-07 | When `walletState = CLOSED`, `walletStateReason` must be `EXIT_COMPLETED`. [Exit OS: S6 complete] |
| INV-SC-08 | When `walletState = ACTIVE`, `walletStateReason` must be null. |

## 3.2 Balance Invariants (Payment OS §4.4, §5.2)

| ID | Invariant |
|---|---|
| INV-SC-09 | `availableBalance` = `walletBalance` - `reservedForSettlement`. Always. No exceptions. |
| INV-SC-10 | `walletBalance` >= 0 at all times. [INV-PAY-02] |
| INV-SC-11 | `reservedForSettlement` >= 0 and <= `walletBalance`. |
| INV-SC-12 | `availableBalance` >= 0. Derived from INV-SC-09 + INV-SC-11. |
| INV-SC-13 | `pendingLiability` >= 0. No negative liability. |
| INV-SC-14 | `balance` = `creditedBalance` - `claimedBalance` in GET /wallet/deposit response. (depositPool removed from GET /wallet in v1.1.) |

## 3.3 Withdrawal Schedule Invariants (Payment OS §4 v1.7)

| ID | Invariant |
|---|---|
| INV-SC-15 | If `isWithdrawalDay = false`, `canWithdraw` must be false and `blockedReason` must be `NOT_WITHDRAWAL_DAY` (unless a higher-priority block applies). |
| INV-SC-16 | `withdrawalsToday` + `remainingToday` = `maxWithdrawalsPerDay`. Always. |
| INV-SC-17 | If `remainingToday = 0`, `canWithdraw` must be false. |
| INV-SC-18 | `nextWithdrawalDay` is null when `isWithdrawalDay = true`. Populated otherwise. |
| INV-SC-19 | On a day that is both settlement processing and withdrawal day, `SETTLEMENT_LOCKED` must fire before withdrawal window opens. [PS §4 v1.7 ordering rule] |

## 3.4 Withdrawal Lifecycle Invariants (Payment OS §4.5)

| ID | Invariant |
|---|---|
| INV-SC-20 | Every withdrawal status is one of: `INITIATED`, `COMPLETED`, `FAILED`. No other value. [INV-PS-17] |
| INV-SC-21 | `INITIATED` → `COMPLETED` or `INITIATED` → `FAILED`. No other transitions. No state skipping. |
| INV-SC-22 | If withdrawal remains `INITIATED` beyond `timeoutAt` (P192 = 24hrs), server must force it to `FAILED` with `failureReason = TIMEOUT`. [INV-PS-18] |
| INV-SC-23 | `completedAt` is non-null only when status = `COMPLETED`. Null otherwise. |
| INV-SC-24 | `failedAt` and `failureReason` are non-null only when status = `FAILED`. Null otherwise. |
| INV-SC-25 | `failureReason` is one of: `BANKING_FAILURE`, `TIMEOUT`, `FREEZE_INTERVENED`. No other value. |
| INV-SC-26 | `withdrawalId` is globally unique. No two withdrawals share an ID. |

## 3.5 Cross-Ledger Transfer Invariants (Payment OS §4.6)

| ID | Invariant |
|---|---|
| INV-SC-27 | Transfer is permitted only when `walletState = ACTIVE`. Blocked in HOLD, FROZEN, SETTLING, CLOSED. [PS §4.6] |
| INV-SC-28 | Transfer must not cause `walletBalance` to go below zero. [INV-PAY-02] |
| INV-SC-29 | Both ledger entries (wallet debit + deposit credit) share the same `correlationId`. [PS §4.6] |
| INV-SC-30 | Transfer is atomic — no intermediate state where funds exist in neither ledger. [INV-PS-19] |

## 3.6 Permission Invariants (Constitution §3)

| ID | Invariant |
|---|---|
| INV-SC-31 | Only `role = OWNER` can call `POST /wallet/withdraw`. Server must reject Admin with `NOT_OWNER`. |
| INV-SC-32 | Both `OWNER` and `ADMIN` can call `POST /wallet/deposit/transfer`. |
| INV-SC-33 | Both `OWNER` and `ADMIN` can call all GET endpoints. |
| INV-SC-34 | Permission enforcement is server-side. App-side hiding is cosmetic only — server is authoritative. |

## 3.7 Settlement Invariants (Payment OS §4.4, §5.1)

| ID | Invariant |
|---|---|
| INV-SC-35 | Settlement cycle status is one of: `OPEN`, `LOCKED`, `SETTLED`. No other value. |
| INV-SC-36 | Once `LOCKED`, settlement amount cannot change. [INV-PS-04, INV-PS-14] |
| INV-SC-37 | `reserveBadge` is `PROVISIONAL` when cycle status = `OPEN`. Changes to `COMMITTED` only after `SETTLEMENT_LOCKED`. |
| INV-SC-38 | `postureVerificationStatus` is one of: `VERIFIED`, `UNVERIFIED`. No other value. [CS §3 POSTURE_UNVERIFIED] |

## 3.8 Compensation Posture Invariants

**REMOVED in v1.1** — `compensationPosture` field removed from GET /wallet. Posture truth belongs on Earnings screen (M2). Wallet uses `walletStateReason` with exact OS trigger terms instead.

## 3.9 Ledger Entry Invariants (Payment OS §4.6, §7.2)

| ID | Invariant |
|---|---|
| INV-SC-41 | `entryId` is globally unique across all wallet ledger entries. |
| INV-SC-42 | Wallet `entryType` is one of: `BASE_PAYOUT`, `BONUS_CREDIT`, `FPV_RELEASED`, `INTERVENTION_SUPPORT`, `CARRY_FEE`, `NETBOX_SECURITY_DEDUCTION`, `FPV_DEDUCTION`, `LIABILITY_AUTO_ADJUST`. No other value. |
| INV-SC-43 | Deposit `entryType` is one of: `INITIAL_DEPOSIT`, `DEVICE_ISSUED`, `DEVICE_RETURN_CREDIT`, `DAMAGE_CLAIM`, `LOSS_RECOVERY`, `SECURITY_PAID`, `SECURITY_FROM_WALLET`, `SETTLEMENT_RELEASE`. No other value. **PENDING_CONFIRMATION: WRITE_OFF.** Payment OS §7.2 lists 8 entry types but does not name a distinct type for device write-off deposit forfeiture (ASSET_LIABILITY_SETTLED from ACS). ACS §4 T_WRITEOFF action 3 says "deposit_forfeited" but PS doesn't define the entry type name. Build spec must confirm: is write-off forfeiture a new entry type (e.g., `WRITE_OFF_FORFEITURE`) or mapped to `LOSS_RECOVERY`? |
| INV-SC-44 | `direction` is one of: `CREDIT`, `DEBIT`. No other value. |
| INV-SC-45 | `connectionId` is non-null only for `BASE_PAYOUT` and `BONUS_CREDIT`. Null for all other wallet entry types. |
| INV-SC-46 | `netboxId` is non-null for `CARRY_FEE`, `NETBOX_SECURITY_DEDUCTION` (wallet) and `DEVICE_ISSUED`, `DEVICE_RETURN_CREDIT`, `DAMAGE_CLAIM`, `LOSS_RECOVERY` (deposit). Null otherwise. |
| INV-SC-47 | `conditionRef` is non-null only for deposit entries `DAMAGE_CLAIM` and `LOSS_RECOVERY`. Null otherwise. |
| INV-SC-48 | In GET responses, all amounts are display-formatted strings. No negative amounts — direction indicates credit/debit. In POST requests, amounts are paise (int64, positive). |
| INV-SC-49 | Every ledger entry is immutable once written. No updates, no deletes. [INV-PAY-04, E1] |

## 3.10 Exit / Settling Invariants (Exit OS §4.5, Payment OS §4.7)

| ID | Invariant |
|---|---|
| INV-SC-50 | `walletState = SETTLING` is entered only via Exit OS trigger (EXIT_TRIGGER_TRANCHE_1 at S5 entry). No other path. |
| INV-SC-51 | `walletState = CLOSED` is entered only via EXIT_COMPLETED (S6). No other path. |
| INV-SC-52 | CLOSED is terminal. No transition out of CLOSED. |
| INV-SC-53 | In SETTLING state, no withdrawals, no transfers. All actions blocked. |

## 3.11 Display Formatting Invariants

| ID | Invariant |
|---|---|
| INV-SC-54 | GET responses: all monetary amounts are display-formatted strings (e.g., "₹12,500"). Server owns formatting. App renders as-is. POST requests: amounts are paise (int64). Error responses: amounts are paise (computation context). [Constitution §13 Rule 1: no business logic in app.] |
| INV-SC-55 | All timestamps are ISO 8601 with timezone (+05:30). App renders in local format. |
| INV-SC-56 | All enum values are UPPER_SNAKE_CASE. App maps to label keys for display. Never renders raw enum. |
| INV-SC-57 | Nullable fields are explicitly null in JSON (not absent). App must handle null for every nullable field. |

---

## DESIGN QUESTIONS

### Resolved from existing documents

| ID | Question | Resolved from | Answer |
|---|---|---|---|
| DQ-01 | Settlement line-item breakdown on home? | Module Template §7 (Non-Scope): "Does not show settlement line items on Home" | **No.** Total on `/wallet` home. Line items in `/wallet/earnings` only. |
| DQ-02 | Liability type breakdown on home? | Module Template §7 (Non-Scope): same boundary | **No.** Total `pendingLiability` on home. Type breakdown in earnings drill-down only. |
| DQ-03 | Deposit `cashStatus` visible to CSP? | Module Template §2.3: internal processing states not exposed to CSP | **No.** CSP sees `reserveBadge` (PROVISIONAL/COMMITTED) only. `cashStatus` is internal. Remove from deposit response or mark internal-only. |
| DQ-05 | Exact P175 withdrawal days? | Module Template §2.2: P175 is a parameter, not a fixed value. Contract defines field shape, not config values. | **Not a contract question.** Contract defines `isWithdrawalDay` (boolean) + `nextWithdrawalDay` (date). Actual days are runtime config. Example values used. |

### Open (requires founder decision)

| ID | Question | Context | Decision |
|---|---|---|---|
| DQ-04 | Should `GET /wallet/earnings` support filtering by `entryType`? | Not in any OS spec or module template. Product decision. | **No filter in v1. Group by cycle.** (Founder decision: 2026-04-05) |

---

*Wallet Surface Contract v1.2 | April 5, 2026*
*Source: Payment OS v1.8, Compensation OS v1.9, Asset Custody OS v1.5, Exit OS v1.7, Constitution v2.1 §3 + §13*

**v1.1 → v1.2 changes:**
1. INV-SC-02: Fixed HOLD to block withdrawal. Only ACTIVE allows withdrawal. [PS §4.1, PS §4 Withdrawal Window]. Previous version incorrectly said HOLD allows withdrawal — accepted founder instruction over OS authority.
2. INV-SC-43: Flagged WRITE_OFF as PENDING_CONFIRMATION. PS §7.2 has no named entry type for device write-off deposit forfeiture. Build spec must confirm.
3. §1.3 deposit entry type enum: added PENDING_CONFIRMATION note for write-off.

**v1.0 → v1.1 changes:**
1. `walletStateReason`: replaced invented terms with exact OS trigger terms (FINANCIAL_HOLD, PAYOUT_FROZEN from Comp OS §3; EXIT_TRIGGERED, EXIT_COMPLETED from Exit OS)
2. GET response amounts: display-formatted strings ("₹12,500"). POST request amounts: paise (int64). Error amounts: paise. [Constitution §13 Rule 1]
3. Removed `compensationPosture` from GET /wallet — belongs on Earnings screen (M2), not wallet home
4. Removed `depositPool` from GET /wallet — belongs on GET /wallet/deposit (Screen 4). Wallet Home is a decision surface.
5. Removed §2.9 (posture labels), INV-SC-39, INV-SC-40
6. Updated INV-SC-02 (HOLD allows withdrawal), INV-SC-04–07 (exact OS reason terms), INV-SC-14 (moved to /deposit), INV-SC-48 + INV-SC-54 (amount formatting rules)
