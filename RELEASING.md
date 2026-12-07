# Instruction For Creating New `universal-sierra-compiler` Releases

1. Create a new branch.
2. Bump version in `Cargo.toml`.
3. Create a pull request with title `Release MAJOR.MINOR.PATCH`.
4. Merge introduced changes to master branch.
5. Manually dispatch release workflow on Github from `master` branch.

# Notes

**If** the release contains release candidate of Cairo dependencies, USC
should also be a release candidate.

**If** the release contains patch update (e.g. from `1.10.0` to `1.10.1`) of Cairo dependencies, USC
should also be a patch update.

**Unless** the release contains patch update (e.g. from `1.10.0` to `1.10.1`) of Cairo dependencies,
tests for new version should be added.
