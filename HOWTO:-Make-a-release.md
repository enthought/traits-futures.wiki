# How to make a Traits Futures release

These are notes on the steps involved in a making a Traits Futures release. Right now, Traits Futures is a fairly lightweight project, so we tend to make releases directly from the master branch (or *almost* directly from the master branch; see below for details).

## Pre-release

Ideally, the code in the `main` branch should never be that far away from being releasable. Here's a checklist of things to think about:

* Review issues for anything that should go into the release
* Review outstanding PRs to decide which ones should go into the release
* Make sure that the changelog is up-to-date
  * Does the changelog need migration guidelines?
  * Is there a release date included in the changelog?
* Do all tests pass with current versions of dependencies?
* Are there significant portions of the code missing test coverage?
* Do all the documentation examples work as expected?
* Does the documentation build have any obvious problems?

Once you're satisfied that the code is in releasable state, move on to the release process.

## Release steps

These are the steps for a new feature release. Here we assume that the version number for the release is 0.3.0.

* On the main branch, bump the version number from "0.3.0.dev0" to "0.4.0.dev0"
  * `git checkout main`
  * `git checkout -b bump-version-for-continued-development`
  * Now edit the version number in `version.py`
  * `git add traits_futures/version.py`
  * `git commit -m "Bump version for continued development"`
  * `git push --set-upstream origin bump-version-for-continued-development`
  * `gh pr create --fill`
  * Await appropriate levels of human and machine review
  * `gh pr merge bump-version-for-continued-development`

* From the commit immediately before the version bump commit above on `main`, create a target branch for the release:
  * `git checkout main`  # assuming you haven't yet pulled in the new commit on main
  * `git checkout -b maint/0.3`
  * Push the branch: `git push --set-upstream origin maint/0.3`
* From the `maint/0.3` branch, create a new release branch that we'll use for the release PR:
  * `git checkout -b release/0.3.0`
* On the `release/0.3.0` branch, edit `version.py` to the correct release version (e.g., from `"0.3.0.dev0"` to `"0.3.0"`)
* Stage, commit and push:
  * `git add traits_futures/version.py`
  * `git commit -m "Bump version for release"`
  * `git push --set-upstream origin release/0.3.0`
* Create a PR *against the release branch*, e.g., using `gh`: `gh pr create --base maint/0.3 --fill`
* After appropriate levels of human and machine review, merge the PR: `gh pr merge release/0.3.0`
* Tag ...



