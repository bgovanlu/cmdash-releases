# CMDash Releases

This repo publishes **release metadata only** (version tags and release
notes) for [CMDash](https://cmdash.net) — no source code.

CMDash's source repository is private. GitHub's release API returns 404 to
unauthenticated callers on private repos regardless of whether a release
exists, so the running app's Settings > Updates page (`GET
/system/updates/check`) can't check the private repo directly without
embedding a credential in every deployed image — including on-prem
installs — that would also grant read access to the private source tree.

This repo exists to break that coupling: it's public, so the unauthenticated
release-list API works, and it has nothing in it worth protecting.

Each release here corresponds 1:1 with a tagged release of the private
`cmdash` repo, and carries the same version number and the same
CHANGELOG.md excerpt as release notes.
