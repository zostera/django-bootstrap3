# Changelog

## Unreleased

- **Breaking:** Raise the Python floor from 3.11 to 3.11.5. soupsieve 4, which carries the fix for four denial-of-service advisories, requires 3.11.5, so a floor of 3.11 forced the resolver to keep a vulnerable soupsieve on 3.11.0 through 3.11.4. Those four patch releases are from 2022 and 2023 and were never covered by our tests, which have only ever run the newest 3.11.
- Add `.gitattributes` with `* text=auto`, so the repository stores text files with LF whatever the committing machine used. `.editorconfig` asked for this and could not enforce it.
- Drop `max_line_length` for Python from `.editorconfig`. It said 88 while ruff enforces 120, so an editor honouring it flagged code that passes lint.

- Fail `just lint` on trailing whitespace, and strip it in `just format`. `.editorconfig` asked for it and nothing enforced it, so it depended on each person's editor. Markdown hard line breaks, which are exactly two trailing spaces, are preserved.
- Fail `just lint` if `CHANGELOG.md` has more than one `## Unreleased` heading, or has it below a released section. Branches that each add the heading merge without a conflict.
## 26.3 (2026-10-11)

- **Breaking:** Drop support for Python 3.10, end of life since 2026-10-01. The floor is now Python 3.11.
- Add a system check that warns about keys in the `BOOTSTRAP3` setting that the package does not read, such as `base_url`, `set_required` and `set_disabled`, all removed in 11.0.0 (`bootstrap3.W001`, #1144). Silence it with `SILENCED_SYSTEM_CHECKS` if you keep extra keys deliberately.
- Cover `renderers.py` and `components.py` with tests, reaching 100% of statements and branches, and hold it there with `fail_under = 100`.
- Cover `utils.py` and `forms.py` with tests. `remove_css_class`, `handle_var`, the `{% buttons %}` tag's argument parsing, every `render_button` size and type, and the standalone error renderers had no tests.
- Cover pagination with tests. `get_pagination_context` and the `bootstrap_pagination` and `bootstrap_url_replace_param` tags had no tests at all.
- Remove an unreachable guard in `get_pagination_context`: `pages_to_show` is already an integer of at least one by that point, so the half window cannot be negative.
- Run `coverage report` in CI, so the `fail_under` floor is enforced there and not only on a developer's machine.
- Add `just release-check` to list `src/` changes against changelog entries before a release.
- Show commits that touch nothing in `src/` in `just release-check` as a second group, instead of hiding them. Tooling, CI and documentation changes belong in the release notes too, and the old output read as a complete list while being a filtered one.
- Fail `just build` when `uv.lock` does not name the version in `pyproject.toml`, and add `just relock` to fix it. `uv sync --frozen` does not check the project's own version, so a stale lock passed every packaging check.
- Add a 15-minute `timeout-minutes` to every CI job.
- Fail the CI gate when any job fails, not only the test matrix. A failing docs or packaging build could previously be merged.
- Harden the GitHub workflows: the Dependabot job gates on the pull request author instead of `github.actor`, `ci.yml` declares a read-only `contents: read` token, and the publishing job no longer restores a cache.
- Fail `just lint` on invisible and bidirectional control characters, which can hide code from review (Trojan Source, CVE-2021-42574), and remove two such characters from `docs/settings.rst`.
- Add `typos` spell checking to `just lint`.
- Remove unused GDAL install from CI and the stale commented-out GIS test field.
- Test on Python 3.15 against Django 6.1 and `main`. The job is non-blocking and 3.15 is not advertised as supported, because no Django release claims it yet.
- Remove `.github/stale.yml`. It configured the Probot Stale app, archived upstream since 2023, and no other Zostera package carries it.
- Document that the `jquery_url` default, `//code.jquery.com/jquery.min.js`, is a CDN alias that still serves jQuery 1.11.1 from 2014 rather than the current release (#1162). It only reaches a page through `include_jquery` or the jQuery tags, all of which are off by default. The default is unchanged; pin a version yourself if you rely on this package for jQuery.
- Link the README's maintenance-mode section to the django-bootstrap5 guide for migrating from django-bootstrap3 (#1160).
- Fix README: restore the canonical `##` headings for the last four sections, and correct the example-app command from the long-gone `make example` to `just example`.
- Note in MAINTAINING.md why the `Django` dependency carries no upper bound.
- Add a maintenance-round section and release-note ordering convention to MAINTAINING.md.
- Add a Dependency updates section to MAINTAINING.md, describing how Dependabot pull requests are approved and merged.
- Say in MAINTAINING.md that `just release-check` reporting no `Unreleased` entries straight after a cut means nothing is pending, not that the changelog was lost.
- Add the shared AI assistance policy to CONTRIBUTING.md.
- Add a `CLAUDE.md` shim that imports `AGENTS.md`, so Claude Code loads the project instructions, and trim `AGENTS.md` to what cannot be read from the repo itself.

## 26.2 (2026-07-30)

- Note in MAINTAINING.md that the pinned Bootstrap 3.4.1 CDN version is confirmed final (no 3.x releases expected), matching the note already in django-bootstrap4.
- Fix XSS: a field `label` containing a quote could break out of the auto-generated `placeholder` attribute and inject arbitrary HTML/JS, because the placeholder value was wrapped in `mark_safe()` before being written into the widget's attrs.
- Remove `IS_DJANGO5`/`DJANGO_VERSION` from `bootstrap3.utils` — dead now that the Django floor is 5.2 (was a compatibility bridge for pre-5.0 aria-describedby rendering).
- Add MAINTAINING.md (version-support policy, release process); add scope statement and PR-review checklist to CONTRIBUTING.md.
- Add support for Django 6.1.
- Drop support for Django 4.2 (EOL).

## 26.1 (2026-01-03)

- Refactor release workflow to tag-based publishing via GitHub Actions (#1102).
- Remove tests folder from coverage source (#1100).
- Add smoke test (#1101).
- Remove support for Django 5.1 (#1098).
- Fix tox and CI (#1098).

## 25.3 (2025-11-14)

- Remove support for Python 3.9 (EOL) (#1091, #1093).
- Add support for Python 3.14 (#1089).
- Add support for Django 6.0 (#1088).

## 25.2 (2025-07-31)

- Add support for Django 5.2 (#).
- Symlink CHANGELOG.md into docs for Sphinx (#1076).
- Drop support for Django 5.0 (EOL) (#1075).
- Use `astral-sh/setup-uv` in GitHub Actions (#1080).
- Use `uv build` and setup-uv (#1081).
- Use `uv.lock` in GitHub Actions (#1082).

## 25.1 (2025-02-28)

- Add support for Python 3.13 (#1064, #1065).
- Use uv and just for package management (#1064).
- Drop support for Python 3.8 (EOL) (#1061).

## 24.3 (2024-09-18)

- Add support for Django 5.1 (#1013).

## 24.2 (2024-04-17)

- Reinstate setuptools_scm for build (#965).

## 24.1 (2024-04-16)

- Remove support for Django 3.2 (EOL) (#962).
- Remove setuptools_scm (#961).
- Fix Read the Docs (#958).

## 23.6 (2023-12-28)

- Use setuptools_scm to build package content (#920).

## 23.5 (2023-12-24)

- Fix Django versions in test matrix (#900).
- Use ruff instead of black for formatting (#901).
- Add support for Python 3.12 (#905).
- Add support for Django 5.0 (#904, #906).
- Revert packaging tools to setuptools, build, tox and twine (#908).

## 23.4 (2023-06-28)

- Fix inline form spacing (#892).

## 23.3 (2023-06-27)

- Fix example (#886).
- Remove support for Python 3.7 (EOL) (#889).
- Fix radio buttons in Django 4 (#887).
- Fix check order of CheckboxSelectMultiple and RadioSelect (#859).

## 23.2 (2023-06-08)

- Switch to Hatch (#880).
- Reinstate coveralls (#880).
- Fix readthedocs config (#844).
- Remove version restriction on importlib-metadata (#843).
- Replace m2r2 with sphinx-mdinclude (#842).
- Update packaging, reduce dependencies (#849).
- Drop support for Django 4.0 (#849).
- Fix example (#853).

## 23.1 (2023-04-02)

- Add support for Django 4.2 (#828).
- Update requirements and packages (#828).
- Stop using coveralls (#829).

## 22.2 (2022-11-22)

- Add support Python 3.11 (#775).

## 22.1 (2022-08-08)

- Add support for Django 4.1 (#718).
- Drop support for Django 2.2 (EOL) (#718).

## 21.2 (2021-12-27)

- Drop support for Django 3.1 (EOL, #632).
- Drop support for Python 3.6 (EOL, #632).
- Fix CI (#632).

## 21.1 (2021-11-03)

- Switch to a [CalVer](https://calver.org) YY.MINOR versioning scheme. MINOR is the number of the release in the given year. This is the first release in 2021 using this scheme, so its version is 21.1. The next version this year will be 21.2. The first version in 2022 will be 22.1.
- Add support for Django 4 and Python 3.10 (#579).

## 15.0.0 (2021-04-10)

- Drop support for Django 3.0, extended support stopped on 2021-04-01).
- Add support for Django 3.2.
- Fix `render_alert` (#488)
- Rename AUTHORS.md to AUTHORS, remove authors section from documentation.
- Revert to setuptools for packaging.
- Add docs and tests to sdist (#494).
- Use GitHub Actions for CI.

## 14.2.0 (2020-10-13)

- Reformat CHANGELOG.
- Fix Django 3.1 warning in test app settings.
- Update black.
- Replace m2r with m2r2 to support Sphinx3.
- Add Python 3.9 to test matrix.

## 14.1.0 (2020-07-02)

- Fix coveralls.
- Explicitly support Django 3.1 in tox matrix.

## 14.0.0 (2020-06-22)

- Drop support for Python 3.5 and Django 2.1.
- Use Poetry (<https://python-poetry.org/>) for dependency management and packaging.
- Change documentation to support main branch rename to 'main'.
- Fix settings override bug (fixes #388).
- Use Markdown for README.
- Fix Travis, ReadTheDocs and tox configurations.
- Update Makefile with lessons learned from other packages.

## 12.1.0 (2020-05-01)

- Distinguish between help text and errors (fixes #479)

## 12.0.3 (2019-12-21)

- Update changelog

## 12.0.2 (2019-12-21)

- Revert of #453, which turned out to break checkboxes (fixes #467)
- Update requirements and fix `make docs`
- Replace `force_text` with `force_str`, removes warnings

## 12.0.1 (2019-12-12)

- Reinstate ``bootstrap3.__version__`` (fixes #486)
- Update Makefile, travis and tox configuration (#470)

## 12.0.0 (2019-12-04)

- Drop support for Python 2.7, Django 1.11 and Django 2.0 (#456)
- Fix Deprecationwarning in Python 3.7 (#455)
- Add label class support to form field checkboxes (#453)
- Move development tasks from `setup.py` to `Makefile`
- Fix compatibility with Django 3.0 and master
- Add Django 3.0 to `tox.ini`
- Update versions in `requirements.txt`
- Use Makefile for common tasks
- Drop `MANIFEST.in`, use `setuptools_scm`
- Drop `_version.py`, use version from git tag

## 11.1.0 (2019-08-09)

- Update Bootstrap to 3.4.1 (#459)
- **NOTE** Version 12 will drop support for Python 2.x.x and Django 1.x.x

## 11.0.0 (2018-08-30)

- Support `crossorigin` and `integrity` in urls (#443)
- Switch to explicit Travis tests (#444)
- Fix PyPI classifiers
- Remove obsolete code for Django <= 1.8 (#446)
- Remove obsolete settings `set_required` and `set_disabled` (#445)
- Remove setting `base_url` (#443)

## 10.0.1 (2018-05-02)

- Fix PyPI classifiers

## 10.0.0 (2018-05-01)

- Drop support for Django 1.8 (#434)
- Fix bug in demo app (#430)
- Remove unnecessary `len` call (#424)
- Switched to master as main branch, deleted other branches
- Switched to twine for publication on PyPI

## 9.1.0 (2017-10-27)

- Mention django-bootstrap4 (<https://github.com/zostera/django-bootstrap4>) in README
- Rewrite `tox` test matrix to focus on Django releases rather than Python versions
- Add tests for Django master branch (>= 2)
- Add `label` override for `{% bootstrap_field %}`

## 9.0.0 (2017-07-11)

- Renamed requirements-dev.txt back to requirements.txt because that suits ReadTheDocs better
- Added `error_types` support on `bootstrap3_form` (thanks @mkoistinen and @ickam)
- **BREAKING** Default setting of `error_types` to `non_field_errors` is different from behavior in versions < 9

## 8.2.3 (2017-05-05)

- Renamed requirements.txt to requirements-dev.txt
- Tweaks to tests and CI (see #400)
- Prepared test for geometry fields (disabled, blocked by Django update, see #392)
- Bug fixes for add ons and placeholders (thanks @jaimesanz, @cybojenix and @marc-gist)
- Improve documentation for pagination with GET parameters (thanks @nspo)
- Add unicode test for help_text
- Removed tests for Python 3.2 from tox and Travis CI (no longer supported by Django 1.8)

## 8.2.2 (2017-04-03)

- Fix invalid HTML in help texts (thanks @luksen)
- Added `mark_safe` to placeholder (thanks @ppo)
- Fix DateWidget import for newer Django versions (thanks @clokep)

## 8.2.1 (2017-02-23)

- Support for local languages in `url_replace_param` on Python 2 (#362, thanks @aamalev)
- Correct checking Mapping instance (#363, thanks @aamalev)
- Fix Django 1.11 import bug (see #369)
- Add Django 1.11 and Python 3.6 to tests
- Fix sdist issue with .pyc files

## 8.1.0 (2017-01-12)

- Rolled back subresource integrity (see #353)
- Documentation fix (thanks @clokep)

## 8.0.0 (2017-01-06)

- **BREAKING** For Django >= 1.10 Remove everything to do with setting HTML attributes `required` (#337) and `disabled` (#345)
- Add `id` parameter to bootstrap_button (#214)
- Add `set_placeholder` to field and form renderers (#339, thanks @predatell)
- Default button type to `btn-default`
- Add `addon_before_class` and `addon_after_class` (#295, thanks @DanWright91 and others)
- Fix handling of error class (#170)
- No size class for checkboxes (#318, thanks @cybojenix)
- Fix warnings during install (thanks @mfcovington)
- Fix rare RunTimeError when working without database (#346, thanks @Mactory)
- Add subresource integrity to external components (thanks @mfcovington and @Alex131089)
- Several improvements to documentation, tests, and comments. Thanks all!

## 7.1.0 (2016-09-16)

- Print help text and errors in their own block (#329, thanks @Matoking)
- Improved page urls in pagination (fixes #323)
- Changed setup.py to allow `setup.py test` run tests
- Removed link target from active page in pagination (fixes #328)
- Fixed example for bootstrap_label (fixed #332)
- Fixed tests to support Django 1.10 handling of required attribute, see #337 (needs fixing)
- Added tests for Django 1.10
- Bootstrap to 3.3.7

## 7.0.1 (2016-03-23)

- Fixed bug with widget attrs consistency (@onysos)

## 7.0.0 (2016-02-24)

- Dropped support for Django < 1.8
- Dropped support for Python < 2.7
- Fix page number bug (thanks @frewsxcv)
- Fix template context warning (thanks @jieter and @jonashaag)
- Update to Bootstrap 3.3.6 (@nikolas)
- Show links and newlines in messages (@jakub3279)
- CSS classes arguments passed to the bootstrap_form are now working (@gordon)
- Support for Django 1.9/Python 3.5 (@jieter and @jonashaag)
- Better Travis CI Django versions (thanks @jonashaag)
- Improved handling of messages in `bootstrap_messages` (thanks @frewsxcv and @rjsparks)

## 6.2.2 (2015-08-20)

- Bug fix for escaped icons in buttons (reported by @jlec)

## 6.2.1 (2015-08-19)

- Bug fix for whitespace in label placeholders (@Grelek)

## 6.2.0 (2015-08-15)

- Improved tests
- Make simple_tag output safe in Django 1.9
- Better support for MultiWidgets (@xrmx)
- Better documentation (@Moustacha)

## 6.1.0 (2015-06-25)

- Upgrade to Bootstrap 3.3.5
- Properly quote help text (@joshkel)

## 6.0.0 (2015-04-21)

- No more media="screen" in CSS tags, complying to Bootstraps examples

## 5.4.0 (2015-04-21)

- No more forcing btn-primary when another button class is specified (@takuchanno2)
- Added value option to buttons (@TyVik)
- Switched CDN to //maxcdn.bootstrapcdn.com/bootstrap/3.3.4/ (@djangoic)

## 5.3.1 (2015-04-08)

- Fix Django 1.8 importlib warnings
- Set defaults for horizontal-form to col-md-3 for label, col-md-9 for field
- Various bug fixes
- Fix version number typo

## 5.2.0 (2015-03-25)

- Upgrade to Bootstrap 3.3.4
- Fix required bug for checkboxes
- Various bug fixes

## 5.1.1 (2015-01-22)

- Fix checkbox display bug

## 5.1.0 (2015-01-22)

- Make Bootstrap 3.3.2 default
- Fix issue #140 (bad behaviour in Python 3)

## 5.0.3 (2014-12-02)

- Fixing tests for older Django and Python versions

## 5.0.2 (2014-11-24)

- Cleaning up some mess in 5.0.1 created by PyPI malfunction

## 5.0.1 (2014-11-21)

- Bug fixes and update to Bootstrap 3.3.1

## 4.11.0 (2014-08-19)

- Improved handling and control of form classes for error and success

## 4.10.1 (2014-08-18)

- Bug fixes, test fixes, documentation fixes

## 4.10.0 (2014-08-12)

- Template tag `bootstrap_icon` now supports a `title` parameter

## 4.9.2 (2014-08-11)

- Fixed bug causing problems with setting classes for horizontal forms

## 4.9.1 (2014-08-10)

- Fixed test for Django 1.4

## 4.9.0 (2014-08-09)

- New parameter `href` for `bootstrap_button`, if provided will render `a` tag instead of `button` tag

## 4.8.2 (2014-07-10)

- Internal fixes to master branch

## 4.8.1 (2014-07-10)

- Make extra classes override bootstrap defaults

## 4.8.0 (2014-07-10)

- Introduced new setting `set_placeholder`, default True

## 4.7.1 (2014-07-07)

- Fixed rendering of various sizes (as introduced in 4.7.0)
- Upgrade to Bootstrap 3.2.0 as default version

## 4.7.0 (2014-06-04)

- `size` option added to formsets, forms, fields and buttons

## 4.6.0 (2014-05-22)

- new `bootstrap_formset_errors` tag

## 4.5.0 (2014-05-21)

- bug fixes in formsets
- new formset renderer
- new `bootstrap_form_errors` tag

## 4.4.2 (2014-05-20)

- documentation now mentions templates

## 4.4.1 (2014-05-08)

- bug fixes
- documentation fixes
- test coverage on coveralls.io

## 4.4.0 (2014-05-01)

- added `bootstrap_alert` template tag

## 4.3.0 (2014-04-25)

- added `required_css_class` and `error_css_class` as optional settings (global) and parameters (form and field rendering)

## 4.2.0 (2014-04-06)

- moved styling of form level errors to template
- bug fixes

## 4.1.1 (2014-04-06)

- moved all text conversions to text_value

## 4.1.0 (2014-04-05)

- typo fix and internal branching changes

## 4.0.3 (2014-04-03)

- fixed checkbox label bug in vertical and inline forms

## 4.0.2 (2014-04-02)

- fixed bug in vertical form rendering

## 4.0.1 (2014-03-29)

- fixed unicode bug and added unicode label to tests

## 4.0.0 (2014-03-28)

- use renderer classes for generating HTML
- several bug fixes

## 3.3.0 (2014-03-19)

- use Django forms css classes for indicating required and error on fields

## 3.2.1 (2014-03-16)

- improved form rendering

## 3.2.0 (2014-03-11)

- support for addons

## 3.1.0 (2014-03-03)

- improve compatibility with Django < 1.5

## 3.0.0 (2014-02-28)

- added support for themes (fix issue #74)
- show inline form errors in field title (fix issue #81)
- fixed bugs in demo application
- update to newest Bootstrap (fix issue #83)

## 2.6.0 (2014-02-20)

- new setting `set_required` to control setting of HTML `required` attribute (fix issue #76)

## 2.5.6 (2014-01-23)

- project refactored
- added skeleton for creating documentation (fix issue #30)
- fixed `FileField` issues
