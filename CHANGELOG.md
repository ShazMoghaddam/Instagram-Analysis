# Changelog

All notable changes to this project are listed here. Versions are dated by month, like `v2026.11`.

## Unreleased

- The checks can be started by hand from the Actions tab, for when GitHub misses a push to main
- bezel-charts is now pinned to exactly 1.12.0 instead of a minimum version. The checks redraw every chart
  and compare it byte for byte, so a new Bezel Charts release could fail them on unrelated pull requests.
  Future upgrades come as a Dependabot pull request, with the charts redrawn on that branch before merging
- Charts redrawn with Bezel Charts 1.12.0. The numbers are unchanged; only small drawing details differ
- New Redraw charts workflow: on Dependabot's pull requests it redraws the charts, commits them to the same
  pull request and runs the checks again. It stops without committing if anything other than the charts
  changes. It uses the shared workflow from Bezel Charts 1.12.1, so a fix there reaches every project
- Dependabot now gives bezel-charts a pull request of its own, checked monthly, and groups the other packages
  and the GitHub Actions
- The checks can be run by hand from the Actions tab
- Removed the fixed random seed from the chart scripts. Bezel Charts has drawn the same SVG every time since
  1.11.0, so it was no longer needed. The charts are unchanged
- Each chart now has a data snapshot next to it (`charts/<name>.spec.json`, from Bezel Charts 1.13.0): the
  exact data and options it was drawn from. If a future Bezel Charts release changes what a chart says, not
  just how it looks, the Redraw charts workflow stops and asks for a look instead of committing. Bezel Charts
  is now 1.13.0, which draws every chart exactly as before

## v2026.11 · November 2026

A full rebuild, from a single notebook into a tested, reproducible audit.

### Fixed

- The first version said Reels and videos engage more and that some categories win more followers. Both gaps are the
  size chance produces, and the report now says so with tests
- The linear regression predicted the engagement rate from the columns it's calculated from. It's replaced by honest
  models that only use what's known before posting, trained on earlier posts and tested on later ones
- Averages were thrown by 262 posts with rates over 100%. Comparisons now use medians and rank-based tests
- The analysis didn't check where the data came from. It now sets out five signs that the dataset was generated

### Added

- A findings report with seven findings, written from the data by `findings/build.py`
- Seven charts and three headline tiles, all drawn with [bezel-charts](https://pypi.org/project/bezel-charts/)
- A check on how many "significant" results chance alone produces, with a shuffle test and a correction for many tests
- Tests, an automatic check on every pull request, Dependabot and a security policy
- Social preview image in `assets/social-preview.png`

### Changed

- New folder structure: `data/`, `findings/`, `notebooks/`, `charts/` and `tests/`
- README rewritten around the findings
- Notebook rewritten and moved to `notebooks/instagram_analysis.ipynb`
- Data moved to `data/instagram_analytics.csv`, unchanged

## December 2025

- First version: one notebook and a README
