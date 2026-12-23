---
participants: [technicalpickles]
---

# Releasing through a release pull request

technicalpickles asked for the Steading repositories that release to use [release-please](https://github.com/googleapis/release-please), and for the release process to be written down here with release-please as a path through it.

## What was decided

release-please sits in front of the release workflow and doesn't replace it. It keeps a release pull request open that names the next version. Merging it tags the merged commit, and the pushed tag starts the same `release.yml` a hand-pushed tag does, so releases stay immutable, attested, and annotated by communiqué.

- A person still chooses the version, by merging the release pull request, by overriding it with a `Release-As:` footer, or by tagging by hand.
- Before 1.0 a breaking commit takes a new minor version, and `feat` or `fix` takes a patch version.
- release-please writes no changelog and creates no GitHub release.
- The repositories it starts with are skift, mill, and horizon, which release from a pushed tag.
- It acts as a GitHub App, because a tag or pull request made with `GITHUB_TOKEN` starts no workflow.

## What was passed over

- **release-please creating the GitHub release.** A published release is immutable, so the release workflow couldn't add its files to it. A draft release would have meant changing each repository's release workflow to fill a release it didn't create.

## What stayed open

- Creating the App and giving it to each repository takes an organization owner.
- Whether thicket and Workshop, which version their releases their own way, and almanac, which has no releases, take the same path.
