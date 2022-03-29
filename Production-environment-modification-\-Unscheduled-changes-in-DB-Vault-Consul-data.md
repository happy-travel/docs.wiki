### Unscheduled changes in DB/Vault/Consul data.

- Someone from the Development team (the initiator) realizes the necessity to change some data before the next release.
- The initiator approves these changes with any representative from the Development team (the representative).
- The initiator approves with the representative the plan how to ensure that the changes does not break the production environment once they are deployed.
- If the changes are to be made in the database, then the representative makes the decision whether a backup is required.
- The representative informs the DevOps team about the necessity to deploy changes before the release and gives detailed instructions according to which the changes must be made.
- If the changes are to be made in the database and the backup is necessary, then the DevOps team makes a backup.
- DevOps team deploys data changes according to the instructions.
- The initiator ensures that the changes does not break the production environment using the instructions previously approved by the representative.