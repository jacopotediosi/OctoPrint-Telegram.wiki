# Contribution guidelines
:warning: Every contribution must comply with the [Contribution Guidelines](https://github.com/jacopotediosi/OctoPrint-Telegram/blob/master/CONTRIBUTING.md).

# Branches

- The `master` branch must always reflect the **latest plugin release**, excluding updates related to documentation or GitHub workflows / templates.
- All new code and pull requests must target the `devel` branch.
- Changes are developed and tested in `devel`, then merged into `master` during release.

# Releases

To publish a new release:

1. Update `pyproject.toml` with the new version number.  
   Use the format `x.y.z`, where:
   - `z` = bugfix release
   - `y` = feature release
   - `x` = major/incompatible changes
2. Commit this change to the `devel` branch.
3. Merge `devel` into `master`.
4. Create and publish a GitHub release, using a tag that exactly matches the version number (e.g., `1.7.0`).

# To add/remove commands and notifications

- **Each time you add/remove a command or notification, please remember to increment the settings version number in `get_settings_version`.**