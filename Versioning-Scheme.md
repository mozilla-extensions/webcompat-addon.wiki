This project uses the [semantic versioning](https://semver.org/) numbering scheme. To ensure that we can update the add-on directly for release users, we have to follow some rules to allow the update mechanism room for its updates.

Version numbers are set in `package.json` and `src/manifest.json`. They follow a simple `[major].[minor].[patch]` format, where the components get incremeneted following these rules:

* A new `major` version is released every month (tracking Firefox releases) following the new [regular release process](https://wiki.mozilla.org/Compatibility/Interventions_Releases#Interventions_Release_Rotations).
* A new `minor` version is released if we release between major versions, but not via Balrog (for example, an Android Components-only release).
* A new `patch` version is released if we directly ship an update to our release population via Balrog or similar mechanisms.

We make no guarantee about backwards compatibility between versions, but generally there shouldn't be a need to care.
