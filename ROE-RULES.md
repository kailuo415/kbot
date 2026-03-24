# Account Ownership Transfer — ROE Rules

All 6 rules must pass for an automatic transfer to go through.

## The 6 Rules

| # | Rule | Field | If Fails |
|---|------|-------|----------|
| 1 | Region match | `Region__c` vs AE title | Interactive — ask for billing address |
| 2 | No active AE | `AE_Active__c` = FALSE | Reject (no override) |
| 3 | No open opps | `Number_of_Open_Opportunities__c` < 1 | Reject (no override) |
| 4 | Not a customer | `Type` ≠ "Customer" | Reject (no override) |
| 5 | Quinn inactive | `Quinn_Active__c` = FALSE | Reject (no override) |
| 6 | Not P1 | `Priority__c` ≠ "P1" | Reject (no override) |

## BDR/SDR Transfers

| Check | Field Updated | Rule |
|-------|--------------|------|
| BDR_Active__c = FALSE | `SDR__c` | ✅ Transfer allowed |
| BDR_Active__c = TRUE | — | ❌ Reject — BDR active |

> ⚠️ Note: `BDR_Active__c` does NOT block AE ownership transfers. It only blocks BDR/SDR assignment.

## Region Mismatch Handling

- **Region blank + no billing address** → Ask requester for HQ billing address
- **Region blank + billing address exists** → Wait for flow to auto-populate, then recheck
- **Region set but wrong** → Ask for HQ address to verify; if still a mismatch, tag @Kai

> ⚠️ Never change a region that's already set without Kai's approval.

## Escalate to Kai

- Any ROE exception request (other than region mismatch)
- P1 transfers
- BDR disputes
- Any destructive operation
