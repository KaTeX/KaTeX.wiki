## 0. Preparing a Release

* Check new commits since the last version: https://github.com/Khan/KaTeX/compare/(last_version_tag)...master, check for breaking changes and determine new [semantic version](https://semver.org/).
* Update [`CHANGELOG.md`](https://github.com/Khan/KaTeX/blob/master/CHANGELOG.md), following guidelines of [www.keepachangelog.com](https://keepachangelog.com/en/1.0.0/).
* Update [`docs/supported.md`](https://github.com/Khan/KaTeX/blob/master/docs/supported.md) and [`docs/support_table.md`](https://github.com/Khan/KaTeX/blob/master/docs/support_table.md).
* Open a version tracking meta-issue and/or milestone
* Add a SSH key with write access to Khan/KaTeX to ssh-agent and login to npm account with katex ownership using `npm login`

## 1. Creating a Release Branch

1. Checkout a branch tracking Khan/KaTeX master branch: `git checkout -B master origin/master`
> If the branch name is not `master`, a warning that it does not look like a release branch will be shown in step 3, but it is safe to proceed.

> If the remote name of Khan/KaTeX is not `origin`, set an environment variable `ORIGIN` to the remote name in step 3.
2. Pull latest commits: `git pull`
3. Run the release script: `./release.sh (version to release) (next version)`
4. Open a pull request against `master` from `v(version to release)-release`

## 2. Updating the release branch
If KaTeX source code has been changed due to another PR or addressing reviews, it is required to update the SRI hashes again.
1. Checkout the release branch: `git checkout v(version to release)-release`
2. Commit changes and/or merge the latest changes from `master`
3. Run the release script again: `./release.sh (version to release) (next version)`

## 3. Publishing
1. Checkout a branch tracking Khan/KaTeX master branch: `git checkout -B master origin/master`
> If the branch name is not `master`, a warning that it does not look like a release branch will be shown in step 3, but it is safe to proceed.

> If the remote name of Khan/KaTeX is not `origin`, set an environment variable `ORIGIN` to the remote name in step 3.
2. Pull latest commits: `git pull`
3. Run the release script with `-p` option: `./release.sh -p (version to release) (next version)`
4. If GitHub Pages branch is protected, open a pull request against `gh-pages` from `v(version to release)-gh-pages`
5. Create a release note for tag `v(version to release)`, add changelog and upload `katex.tar.gz` and `katex.zip` from the root