This repository contains multiple branches to ensure we're able to track the progress of each build, and to base updates on the top of, for example, the current version shipped to release users.

* `master`: The general development branch. This should contain what's landed in Nightly, or what will be landed in Nightly soon.
* `mozilla/beta`: The GoFaster code currently shipped to Firefox Beta users
* `mozilla/release`: The code currently rolled out to release users
* `rollout/bugNNNNNNN`: Temporary branches used to build versions that get rolled out to release users directly

## When a new Firefox version is released...

To ensure our branches stay updated if we need to build a hotfix update fast, we need to update our branches every time a new Firefox release is published. For that ...

* Merge `mozilla/beta` into `mozilla/release`
* Merge `master` into `mozilla/beta`

## When a patch version has been rolled out to release users...

After the `.xpi` has been rolled out to users, we need to update our branches accordingly. Therefore, ...

* Merge the `rollout/bugNNNNNNN` branch to `mozilla/release`. This is also the code that should be included in `mozilla-release` so the next Firefox dot release includes the sources for new installations.
* Merge `mozilla/release` back to `mozilla/beta`, and land that code in the `mozilla-beta`.
* Merge `mozilla/beta` back to `master`, and land that code in the `mozilla-central`.

On merging backwards, make sure to increase the version number by a minor step, to clearly mark the in-tree version as *newer* than what is being rolled out as an addon update.