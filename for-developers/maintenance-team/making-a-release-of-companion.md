---
title: Making a Companion Release
sidebar_label: Making a Companion Release
sidebar_position: 1
description: Steps to make a new release
---

This is the release procedure for Companion, not for modules. You probably don't want this file.

## Major/minor release

### Companion Core

- Starting on the main branch, ensure your local copy is up to date
- create and push a `stable-x.x` branch, we will work from this from now on
- Ensure the changelog is updated for the release. `yarn draft:changelog` will generate a draft section from the commit history to start from
  - The section heading must be `## Companion vX.Y.Z - Release Notes`, and the `<!-- DRAFT -->` marker must be removed, as the GitHub release is generated from this section
- Ensure the version in each `package.json` is correct. (unless it was already set to 0.0.0)
- Commit and push any changes you have made
- Ensure the docs are synced to the website, you may need to run the `Sync Docs to Website` workflow for the release branch
  - Make sure the docs got the update, built and deployed https://github.com/bitfocus/website/actions
- Tag and push the new release from your `stable-x.x` branch.
- Merge the result to main, ideally as a fast-forward merge
- Push the updated main
- Make sure the [Create GitHub release](https://github.com/bitfocus/companion/actions/workflows/release.yml) workflow created the new release: https://github.com/bitfocus/companion/releases
- Make sure the builds complete successfully, retry the runs if they fail
- Make sure the [CompanionPi](https://github.com/bitfocus/companion-pi/actions/workflows/companionpi.yml) workflow was triggered for the new tag (the linux arm64 build triggers it automatically), and that it succeeded. If not, run it manually providing the name of the git tag
- Ask the moderators to make a facebook post
- Back on the `main` branch, update the version number to be for the next minor version (eg 3.1.0 should become 3.2.0) and add the new version as an entry in `ConfigReleaseDirs` in `shared-lib/lib/Paths.ts`
- Merge `main` into `develop`, and ensure the version number conflicts are handled correctly
- Run the release, and make sure the top bar doesnt report the build as experimental or out of date

## Patch release

- Read through the commit history of the `main` branch, to see if there are any fixes that should be applied to the stable branch.
  - If you are unsure, reach out to the author of the fix!
- Ensure the changelog is updated for the release. `yarn draft:changelog` will generate a draft section from the commit history to start from
  - The section heading must be `## Companion vX.Y.Z - Release Notes`, and the `<!-- DRAFT -->` marker must be removed, as the GitHub release is generated from this section
- Ensure the version in each `package.json` is correct. (unless it was already set to 0.0.0)
- Commit and push any changes you have made
- Tag and push the new release from your `stable-x.x` branch.
- Make sure the [Create GitHub release](https://github.com/bitfocus/companion/actions/workflows/release.yml) workflow created the new release: https://github.com/bitfocus/companion/releases
  - If this is a patch to an older release line, it will correctly not be marked as the latest release
- Make sure the builds complete successfully, retry the runs if they fail
- Make sure the [CompanionPi](https://github.com/bitfocus/companion-pi/actions/workflows/companionpi.yml) workflow was triggered for the new tag (the linux arm64 build triggers it automatically), and that it succeeded. If not, run it manually providing the name of the git tag
- (Rare) Ask the moderators to make a facebook post
- Run the release, and make sure the top bar doesnt report the build as experimental or out of date
