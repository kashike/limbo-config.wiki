This feature is only available to collaborators.
___
You can now do the following in issues: `~move to <target>`, where `<target>` is one of:
- on the `SpongeAPI` repository:
  - `common` or `sc`: move to SpongeCommon
  - `forge` or `sf`: move to SpongeForge
  - `vanilla` or `sv`: move to SpongeVanilla
  - `configurate`: move to configurate
- on the `SpongeCommon` repository:
  - `api` or `sa`: move to SpongeAPI
  - `forge` or `sf`: move to SpongeForge
  - `vanilla` or `sv`: move to SpongeVanilla
  - `configurate`: move to configurate
- on the `SpongeForge` repository:
  - `api` or `sa`: move to SpongeAPI
  - `common` or `sc`: move to SpongeCommon
  - `vanilla` or `sv`: move to SpongeVanilla
  - `configurate`: move to configurate
- on the `SpongeVanilla` repository:
  - `api` or `sa`: move to SpongeAPI
  - `common` or `sc`: move to SpongeCommon
  - `forge` or `sf`: move to SpongeForge
  - `configurate`: move to configurate

(example: `~move to sf`)

It will automatically:
- open a *new* issue on the target repository
  - the new issue will automatically have assignees and labels transferred over
- comment on the *old* issue with a friendly comment pointing to the *new* issue
- add the `resolution: moved` label to the *old* issue
- close the *old* issue
