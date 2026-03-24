# RevOps Request Routing

How help-revops requests get routed.

## Daily Threads (Automated)

| Thread | Handled By | Frequency |
|--------|-----------|-----------|
| Change of Account Ownership | Kbot (auto) | Every 15 min |
| Merge Requests | Kbot (auto) | Every 15 min |

## Request Routing Table

| Request Type | Route To |
|---|---|
| Account ownership transfer | Daily ownership thread |
| Account merge | Daily merge requests thread |
| Zendesk access | help-noc |
| Cognism access | @Kai |
| Tableau access | @Madeline Noles |
| Marketo questions | @Samuel Allen |
| Webinar requests | @Samuel Allen |
| Tableau access/issues | @Madeline Noles |
| Claude plan invites | IT-Ops |
| Bulk account uploads | @Kai directly |
| Delete/destructive requests | @Kai |
| Salesforce + Claude setup | [Setup doc](https://docs.google.com/document/d/1RafnJuxJaZGNNlqDwnVlLXyuNv2DUnGtw3mu22VMIMM/edit) |
| Anything else unresolvable | @Kai (U05N2CYE0RF) |

## Key Notes

- Region field is **never changed directly** — always use billing address to trigger automation
- Merge requests default to **Salesforce** unless Marketo is explicitly mentioned
- Account ownership changes go in the **daily thread**, not as ad-hoc requests
