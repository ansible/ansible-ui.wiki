# Approvals
Approvals are mechanism of handling collections in system.

Every collection can be in multiple repositories. API in this page returns both Collection info and Repository info. The Approvals page
uses the same API as Collections page. So additional information can be found here.

If the collection is in multiple repositories (lets say 3), API result will contains 3 records:

Collection1 Repository1 <br>
Collection1 Repository2 <br>
Collection1 Repository3 <br>

Note that API returns also pulphref of the collection (see in pulp documentation) and this pulphref is the same for every result. So if you
want to create unique key for the row, it must be combination of collection and repository.

There are three types of repositories:

Rejected, Approved and Staging (also called Needs Review in UI)

We have only Rejected repo called directly Rejected, but we can have multiple repositories with types Approved and Staging.

Additional info can be found in Repositories page.

When collection is uploaded, it is uploaded usually to repository with type Staging, but it does not always have to be the case.

# Rejection process
When user clicks the Reject button on a row (thus tuple Collection and its repository), collection is moved from current repository to Rejected repository - it dissapeares from original repository and appears in Rejected repository. Because collection can be in multiple repositories, repeated call of reject action will only remove the collection from the original repository and collection is not moved to the Rejected repo, because it is already there from previous operation. Collection can not be in one repository multiple times.

Example:
Collection1 is in those three repos: Repository1, Repository2, Repository3 - which will be shown as 3 rows in the UI. User does bulk action reject on all of those three rows.

Collection is moved to Rejected repo and removed from Repository1.
Collection is removed from Repository2 (and not moved to Rejected, because it is already there from previous action).
For Repository3, the same as Repository2.

