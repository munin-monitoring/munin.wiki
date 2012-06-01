The following branches has specific roles and merge strategies.

## develop

This is the branch where the main development takes place.  When you create a topic branch, you can branch and rebase against this before you merge.

## master

This is the branch containing releases.  When a release is ready, it is merged to "master", and a release is tagged here.   Merging is done with "git merge --no-ff"

Helpful git options:

    git config branch.master.mergeoptions "--no-ff"

## debian

This is the main debian packaging branch. New releases for "Debian unstable" is tagged here.

Helpful git buildpackage options:

(Place in .git/gbp.conf for your local repo or debian/gbp.conf for a branch)


    [git-buildpackage]
    git-upstream-branch = master
    git-debian-branch   = debian
    git-sign-tags       = True

### Other packaging branches

If we need to support a specific release, a branch with the same name as the release is created.  This will usually happen in the event of backports, or security releases.

* A security release for "wheezy" should be in the branch "wheezy", with release tags on this branch.

* A backport for "wheezy" should be in the branch "wheezy-backports", with release tags on this branch.