This project uses the[semantic versioning](https://semver.org/) numbering scheme. To ensure that we can update the add-on directly for release users, we have to follow some rules to allow the update mechanism room for its updates.

Version numbers are set in `package.json` and `src/manifest.json`. They follow a simple `[major].[minor].[patch]` format, where the components get incremeneted following these rules:

* A new `major` version is released every time there are changes to the add-on code itself, and not just a change in payloads (UA overrides, interventions, ...). Usually, those changes are not backwards-compatible.
* A new `minor` version is released every time we add a new set of payloads to the tree. These releases should only contain changes to the payloads of the add-on, like adding new UA overrides or deprecating JS interventions. Those changes, in general, should be backwards compatible.
* A new `patch` version is released if we directly ship an update to our release population via Balrog or similar mechanisms.
