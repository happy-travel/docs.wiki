### Planned release.

- The day before release is coming. (Tuesday)
- Maria declares the code-freeze. (By writing in general chat. If necessary, shifts the code-freeze to give time for last important changes to DEV before the release)
- QA team begins to test the DEV environment.
- The release day is coming. (Wednesday)
- QA team finishes the testing and ensures that everything works properly.
- Maria picks time at which the release will take place and approve it with Andrey. (desirable that the picked time is before 14:00 MSK)
- Maria informs the office about the release. (desirable that this happens at least an hour before the release)
- DevOps team backups all databases.
- DevOps team updates data in Consul, Vault according to instructions left by Development team in the channel intended for such instructions. Then the DevOps team deploys all services which have changes since the previous release. (desirable that this happens before 15:00 MSK)
- Andrey informs Maria that the deploy is finished and updated production environment can now be tested.
- QA team tests the production environment.
- If test is successful, then Maria informs the office that the release is finished, so that they can use services normally, sends the release notes to the office and declares code-freeze over.