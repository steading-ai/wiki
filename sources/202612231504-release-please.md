---
participants: [technicalpickles]
---

# A proposal to release through a release pull request

technicalpickles asked for the Steading repositories that release to use [release-please](https://github.com/googleapis/release-please), and for the release process to be written down here with release-please as a path through it. It became a proposal, with a draft pull request in each repository:

- [skift#274](https://github.com/steading-ai/skift/pull/274)
- [mill#131](https://github.com/steading-ai/mill/pull/131)
- [horizon#48](https://github.com/steading-ai/horizon/pull/48)

## What is proposed

release-please sits in front of the release workflow and doesn't replace it. It keeps a release pull request open that names the next version. Merging it tags the merged commit, and the pushed tag starts the same `release.yml` a hand-pushed tag does, so releases stay immutable, attested, and annotated by communiqué.

- A person still chooses the version, by merging the release pull request, by overriding it with a `Release-As:` footer, or by tagging by hand.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/), and a check holds each pull request's title to it, since a squash merge makes the title the commit message.
- Before 1.0 a breaking commit takes a new minor version, and `feat` or `fix` takes a patch version.
- release-please writes no changelog and creates no GitHub release.
- It acts as a GitHub App, because a tag or pull request made with `GITHUB_TOKEN` starts no workflow.

## What was passed over

- **release-please creating the GitHub release.** A published release is immutable, so the release workflow couldn't add its files to it. A draft release would have meant changing each repository's release workflow to fill a release it didn't create.

## What stayed open

- Whether to adopt it.
- Each pull request's `actions.lock` has to be regenerated before its checks can pass.
- A tag pushed by the App starting `release.yml` is untested, because creating the App takes an organization owner.
- Whether thicket and Workshop, which version their releases their own way, and almanac, which has no releases, take the same path.
