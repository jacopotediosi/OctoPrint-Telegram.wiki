# Contribution guidelines
:warning: Every contribution must comply with the [Contribution Guidelines](https://github.com/jacopotediosi/OctoPrint-Telegram/blob/master/CONTRIBUTING.md).

# Branches

- The `master` branch must always reflect the **latest plugin release**, excluding updates related to documentation or GitHub workflows / templates.
- All new code and pull requests must target the `devel` branch.
- Changes are developed and tested in `devel`, then merged into `master` during release.

# Releases

To publish a new release:

1. If, compared to the previous release, you have added/removed a command or notification, remember to increment the settings version number in `get_settings_version`.
2. Update `pyproject.toml` with the new version number.  
   Use the format `x.y.z`, where:
   - `z` = bugfix release
   - `y` = feature release
   - `x` = major/incompatible changes
3. Commit these changes to the `devel` branch.
4. Merge `devel` into `master`.
5. Create and publish a GitHub release, using a tag that exactly matches the version number (e.g., `1.7.0`).