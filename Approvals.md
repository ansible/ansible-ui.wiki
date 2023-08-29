Approvals are mechanism of handling collections in system.

Every collection can be in multiple repositories. API in this page returns both Collection info and Repository info.
If the collection is in multiple repositories (lets say 3), result will contains 3 records:

Collection1 Repository1 <br>
Collection1 Repository2 <br>
Collection1 Repository3 <br>

There are three types of repositories:

Rejected, Approved and Staging (also called Needs Review in UI)

We have only Rejected repo called directly Rejected, but we can have multiple repositories with types Approved and Staging

Additional info can be found also here:
[Repositories](./Hub/Repositories)

When collection is uploaded, it is uploaded usually to repository with type Staging, but it does not always have to be the case.