* Follow [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) for common scenarios as close as possible.

* General naming rules are available by this [link](https://restfulapi.net/resource-naming/).

* _Use_ resource names in front of variable parameters. If a value is a resource ID, the ID part should be omitted:\
❌ `root/:resourceId/action`\
❌ `root/resource-ids/:resourceId/action`\
✔️ `root/resources/:resourceId/action`

* If an action matches with a HTTP verb, a path _must not_ ends with the action name:\
❌ `GET root/resources/:resourceId/get`\
❌ `GET root/resources/:resourceId/get-resource`\
✔️ `GET root/resources/:resourceId/`\
✔️ `GET root/resources/:resourceId/check-out`

* Pass values by query parameters for GET methods when a resource doesn’t have an ID:\
❌ `root/resources/action/:value1/:value2`\
❌ `root/resources/action/param1/:value1/param2/:value2`\
✔️ `root/resources/action?param1=:value1&param2=:value2`

* Use an iteration of a singular parameter name to pass a list by query parameters:\
❌ `root/resources/action?params=:value1,:value2`\
❌ `root/resources/action?params=:value1&params=:value2`\
✔️ `root/resources/action?param=:value1&param=:value2`