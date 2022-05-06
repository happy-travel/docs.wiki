## Branch Naming

* Use following prefixes when name branches:

|Prefix    |Description            | Has a ticket |
|----------|-----------------------|--------------|
|feature   |Tasks from tickets     | Yes          |
|bugfix    |Bug fixes from tickets | Yes          |
|hotfix    |Quick bug fixes        | No           |
|technical |Maintenance works      | No           |

_Pattern:_ `{prefix}/{TICKET-NUMBER}_{PascalCaseShortDescription}`\
_Example:_ `feature/NIJO-88_ImplementBasicPaymentApi`


***

## Template for creating bugs

The task description should consist of:
1. **Name** where it's clear in which service and what is working incorrectly
2. **Steps** to reproduce
3. **AR** - actual result
4. **ER** - expected result
5. **Environment** - PROD or DEV, browser or additional information 
6. **Assigned to** - between frontend and backend teams or team lead

7. _Attachments_ (screenshots, videos, logs, mockups)
8. _Priority_ as tag 