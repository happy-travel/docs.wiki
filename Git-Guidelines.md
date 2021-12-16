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