## Commit naming
`[type APP-ID] description` e.g. `[fix APP-73] fixed mising errors in FormErrorsComponent`

When working on a subbug or other sub task the commit name should include both the parent task id and sub task id like depicted below:

`[type APP-ID/APP-SUBID] description` e.g. `[fix APP-1234/APP-1285] bolded data processing label in feedback view`

Possible `type` values:
 * `fix` - bugfix
 * `feat` - new feature
 * `impr` - improvement
 * `perf` - performance optimization
 * `ref` - refactor
 * `test` - unit tests related
 * `e2e` - end to end tests related
 * `ci` - continuous integration related
 * `devops` - DevOps
 * `bump` - 3rd party modules update
 * `tech` - purely technical staff
 * `docs` - documentation
 * `lint` - formatting
 * `rm` - remove