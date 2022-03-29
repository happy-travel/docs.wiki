### Emergency hotfix release.

- A critical bug is discovered in production environment, which must be fixed as soon as possible, before the next release.
- A representative from the Development team makes a decision that the bug fix must be deployed before the next release.
- Someone from the Development team (the initiator) prepares a fix commit, based on current version of the production environment (not on current master)
- The representative reviews the fix commit and approves it. (other people from the Development team might also help with the review)
- The representative makes the decision on who (the tester) and how will ensure that the fix does not break the production environment once it is deployed.
- The representative makes the decision on which databases to backup. (Usually it is just the database of a fixed service, but in some cases it might be necessary to backup databases of adjacent services)
- The representative informs the QA team about the hotfix.
- The representative informs Andrey that everything is ready for the hotfix deploy and gives the instructions on which services to deploy and which databases to backup.
- Andrey backups the databases according to the instructions.
- Andrey deploys the service that is being fixed.
- Andrey informs QA and Development teams that the hotfix is deployed.
- The representative informs the tester that they can now start testing.
- The tester ensures that the bug was fixed and that the fix does not break anything else.
- The tester informs all teams that the testing succeeded.