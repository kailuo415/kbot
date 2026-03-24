# Account Merge Field Rules

Based on Cloudingo merge rules. See: https://help.cloudingo.com/docs/tools-dedupe-rules-creating-managing-merge-rules

## Master Record Selection

**Rule: Most notes, attachments, activities, etc.**

Cloudingo evaluates the record with the most:
- Tasks
- Notes & Attachments
- Open Activities
- Activity Histories
- Cases
- Opportunities
- Contacts
- Campaign Members

Record with highest total becomes master. Tiebreaker: Newest Modified Date.

## Field Dependencies (Group Fields)

When picking a value from a record, the dependent field MUST come from the same record:

| Controlling Field | Dependent Field |
|-------------------|-----------------|
| Company_Fit__c | Company_Fit_Details__c |
| MC_Previous_Month_Revenue__c | MC_Organization_ID__c |
| Sales_Handoff_Latest_D_T__c | Latest_Sales_Handoff__c |

## Field Rules

| Field (API Name) | Rule | Override Master | Tiebreaker | Options |
|------------------|------|-----------------|------------|---------|
| Account_Priority__c | Prioritized by values | Always override master with a value | Newest Modified Date | VIP - Advanced 365, VIP - Prime, VIP, High Priority - Advanced, High Priority, Onboarding - Advanced 365, Onboarding - Prime, Onboarding - Advanced, Onboarding - Select, Onboarding, Standard |
| Priority__c | Prioritized by values | Always override master with a value | Newest Modified Date | P1, P2, P3 |
| AccountSource | Oldest (ordered by CREATE date) | Always override master with a value | | |
| Company_Fit__c | Prioritized by values | Always override master with a value | Newest Modified Date | Verified ICP, Verified Self-Service, Disqualified, Assumed ICP, Assumed Self-Service |
| CSM_Assigned_Date__c | Oldest (ordered by date field) | Always override master with a value | | Blank as oldest: FALSE |
| CSM_Onboarding_Call_Executed_Date__c | Oldest (ordered by date field) | Always override master with a value | | Blank as oldest: FALSE |
| D_T_Conversation_Latest__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| OwnerId | Preserve Master if not on ignore list | Always override master with a value | Newest Modified Date | Ignore list: Telnyx Marketing |
| AE_Oppty_Intro_Meeting_Latest__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| D_T_Twilio_Comparison_Page_View_Alert__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| D_T_Twilio_Customer_Page_Visit_Alert__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Last_BDR_Activity__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Last_CSM_Activity__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Last_Inbound_Activity__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Last_Sales_Activity__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| MC_Previous_Month_Revenue__c | Highest (numeric) | Always override master with a value | | Blank as oldest: TRUE |
| Next_Last_Meeting__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| of_Contacts__c | Highest (numeric) | Always override master with a value | | |
| Owner_Changed_Date__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Velocity_D_AMC_Created_Latest__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Sales_Handoff_Latest_D_T__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Opportunity_D_T_Closed_Won__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Opportunity_D_T_Created_At__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Opportunity_D_T_Lost_Business__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Opportunity_D_T_Stage_1__c | Newest (ordered by date field) | Always override master with a value | | Blank as oldest: TRUE |
| Duplicate_of__c | Ignore all values | Always override master with a value | | Set to blank |
| useCase__c | Inherit Default | Never override master | | |
| Type | Prioritized by values | Always override master with a value | Newest Modified Date | FCC Disqualified (if none, keep master) |

## Rule Definitions

### Prioritized by values
Pick the first available value from the Options list across all records (in priority order). If tied, use Tiebreaker.

### Oldest (ordered by CREATE date)
Pick value from the record with the earliest CreatedDate.

### Oldest (ordered by date field)
Pick value from the record with the earliest value in that specific date field.

### Newest (ordered by date field)
Pick value from the record with the latest value in that specific date field.

### Highest (numeric)
Pick the highest numeric value across all records.

### Preserve Master if not on ignore list
Keep master's value UNLESS it matches the ignore list. If master is on ignore list, pick from non-master using tiebreaker.

### Inherit Default
Use default merge behavior (master's value wins).

### Ignore all values
Clear this field (set to blank) after merge.

## Override Options

- **Always override master with a value**: Pick based on the Rule, but never pick a blank. If rule would pick blank, keep master.
- **Never override master**: Keep master's value regardless of rule.

## Blank Handling (for date/numeric fields)

- **Blank as oldest: TRUE** — Blank is treated as oldest possible date (beginning of time), so any non-blank value wins
- **Blank as oldest: FALSE** — Only records WITH values are evaluated; blank records are excluded from comparison
