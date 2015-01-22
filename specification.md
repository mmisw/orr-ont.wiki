The spec is currently captured in [SequenceSpec.scala](https://github.com/mmisw/orr-ont/blob/f7b529be959029454e1b4e94f248e12d7bfbac81/src/test/scala/org/mmisw/orr/ont/app/SequenceSpec.scala). Below is the output.

```
$ ./sbt test
...
[info] SequenceSpec
[info]
[info] Get all users (GET /user) should
[info] + succeed and contain the 'admin' user
[info]
[info] Get admin user (GET /user/admin) should
[info] + succeed
[info]
[info] Get non-existent user (GET /ont) should
[info] + fail with not found status
[info]
[info] Create new users (POST /user) should
[info] + fail with no credentials
[info] + succeed with admin credentials
[info] + fail with regular user credentials
[info] + succeed (user2)
[info]
[info] Get a user (GET /user/:userName) should
[info] + succeed
[info]
[info] Check password (POST /user/chkpw) should
[info] + return 200 with correct password
[info] + return 401 with bad password
[info]
[info] Update a user (PUT /user/:userName) should
[info] + fail with no credentials
[info] + succeed with user credentials
[info] + succeed with admin credentials
[info]
[info] Get all orgs (GET /org) should
[info] + succeed
[info]
[info] Get non-existent org (GET /ont) should
[info] + fail with not found status
[info]
[info] Create new orgs (POST /org) should
[info] + fail with no credentials
[info] + fail with regular user credentials
[info] + succeed with admin credentials
[info] + succeed with admin credentials (org2)
[info]
[info] Get members of an org (GET /org/:orgName/members) should
[info] + succeed
[info]
[info] Update an org (PUT /org/:orgName) should
[info] + fail with no credentials
[info] + succeed with member credentials
[info] + fail with non-member credentials
[info] + succeed with admin credentials
[info]
[info] Delete an org (DELETE /org/:orgName) should
[info] + fail with no credentials
[info] + fail with regular user credentials
[info] + succeed with admin credentials
[info]
[info] Get all onts (GET /ont) should
[info] + succeed
[info]
[info] Get non-existent ont (GET /ont) should
[info] + fail with not found status
[info]
[info] Register a new ont (POST /ont) should
[info] + fail with no credentials
[info] + fail with user not member of org
[info] + succeed with org member credentials
[info] + fail with duplicate uri if resubmitted as new
[info] + succeed with admin credentials
[info]
[info] Get an ont with given uri (GET /ont) should
[info] + return the latest version
[info]
[info] Get onts with some filter parameters (GET /ont?orgName=nn) should
[info] + return list containing submission above
[info]
[info] Register a new ont version (PUT /ont) should
[info] + fail with no credentials
[info] + fail with non-member of corresponding org
[info] + succeed with member of corresponding org
[info] + succeed with admin credentials
[info]
[info] Get an ont with given uri (GET /ont) should
[info] + return the new latest version
[info]
[info] Update a specific ont version (PUT /ont) should
[info] + fail with no credentials
[info] + fail with non-member of corresponding org
[info] + succeed with member of corresponding org
[info] + succeed with admin credentials
[info]
[info] Load an ont in triple store (POST /ts) should
[info] + fail with no credentials
[info] + fail with regular user credentials
[info] + succeed with admin credentials
[info]
[info] Reload an ont in triple store (PUT /ts) should
[info] + fail with no credentials
[info] + fail with regular user credentials
[info] + succeed with admin credentials
[info]
[info] Unload an ont from triple store (DELETE /ts) should
[info] + fail with no credentials
[info] + fail with regular user credentials
[info] + succeed with admin credentials
[info]
[info] Delete an ont version (DELETE /ont) should
[info] + fail with no credentials
[info] + fail with non-member of corresponding org
[info] + succeed with member credentials
[info]
[info] Delete a whole ont entry (DELETE /org/) should
[info] + fail with no credentials
[info] + fail with non-member of corresponding org
[info] + succeed with member credentials
[info]
[info] Delete a user (DELETE /user/:userName) should
[info] + fail with no credentials
[info] + fail with regular user credentials
[info] + succeed with admin credentials
[info]
[info] cleanup should
[info] + fail for /ont with no admin credentials
[info] + fail for /org with no admin credentials
[info] + fail for /user with no admin credentials
[info] + fail for /ont with regular user credentials
[info] + fail for /org with regular user credentials
[info] + fail for /user with regular user credentials
[info] + succeed for /ont with admin credentials
[info] + succeed for /org with admin credentials
[info] + succeed for /user with admin credentials
[info]
[info]
[info] Total for specification SequenceSpec
[info] Finished in 9 seconds, 676 ms
[info] 72 examples, 0 failure, 0 error
[info]
[info] Passed: Total 72, Failed 0, Errors 0, Passed 72
```