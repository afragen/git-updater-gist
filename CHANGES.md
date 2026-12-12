[unreleased]

#### 2.7.1 / 2026-12-12
* security: treat a missing privacy flag as unknown (`null`) rather than public, matching Git Updater's fail-closed privacy gate
* security: mark Gist credentials so `set_auth_header()` sets the `gist` identity header without adding it to GitHub requests
* ci: add PHP 8.6 to the test matrix and a PHP 8.5/8.6 deprecation check (`bin/check-php-deprecations.sh`)

#### 2.7.0 / 2026-11-20
* fix WPCS errors in the custom autoloader (missing @package tag, function docblock, short array syntax, array alignment, reserved $class param)
* `construct_download_link()` reads the cached `meta` via a single-column projection instead of the full cache row, so the gist cache is served from the object-cache tier
* security: contribute `gist.github.com`/`gist.githubusercontent.com` to the `github` host set through the new `gu_credential_hosts` filter so the GitHub token is only sent to authorized hosts, and reject a `remote_install()` download link on an unauthorized host (requires Git Updater 14.4+)
* tests: run the PHPUnit suite under wp-env-macos — add phpunit + yoast/phpunit-polyfills dev deps, a coverage config, a `.wp-env.json` (PHP 8.2), a test bootstrap that loads the mounted main Git Updater plugin, and `test`/`test-ms`/`test-coverage`/`wp-env-start`/`wp-env-stop` composer scripts
* ci: pin Composer `config.platform.php` to 8.0 (matching git-updater and the plugin's `Requires PHP: 8.0` header) and regenerate `composer.lock`, so the test suite installs on the same PHP 8.0–8.5 matrix as git-updater; add the PHP 8.0 `--ignore-platform-reqs` CI exception


#### 2.6.0 / 2026-07-24
* add custom autoloader

#### 2.5.0 / 2026-05-31 🎂
* use local variables
* update docblocks

#### 2.4.6 / 2025-09-22
* harden `parse_meta_response()`

#### 2.4.5 / 2025-08-04
* add error checking to `parse_contents_response()`
* un-escape using `use`

#### 2.4.4 / 2025-02-27
* add `added` meta data

#### 2.4.3 / 2025-02-21
* update workflows

#### 2.4.2 / 2025-01-05
* set authentication headers

#### 2.4.1 / 2025-01-02
* update `Gist_API::parse_asset_dir_response`

#### 2.4.0 / 2024-12-30
* update for checking contents, assets, changes, and readmes

#### 2.3.1 / 2024-12-26
* revert fix for deprecated parameter

#### 2.3.0 / 2024-12-23
* updates for expected changes in Git Updater

#### 2.2.0 / 2024-12-11
* add GA to make-pot, releases
* load in `init` for `_load_textdomain_just_in_time`

#### 2.1.0 / 2024-10-31 🎃
* remove `load_plugin_textdomain()`
* update GitHub Actions

#### 2.0.3 / 2023-09-10
* WPCS 3.0.0

#### 2.0.2 / 2022-11-30
* update GitHub Action

#### 2.0.1 / 2022-04-05
* add missing `name` for remote install

#### 2.0.0 / 2022-04-24
* require PHP 7.2+

#### 1.2.1 / 2022-04-03
* need prior slug modification for when no longer single file plugin

#### 1.2.0 / 2022-04-03
* fix slug modification in `Gist_API::parse_gist_meta`

#### 1.1.0 / 2021-07-05
* update readme
* updated for PHP 5.6 compatibility, will remove when WP core changes minimum requirement

#### 1.0.1 / 2021-05-21
* add language pack updating

#### 1.0.0 / 2021-05-11
* update logo branding

#### 0.9.1 / 2021-04-12
* fix PHP error, filter must return value

#### 0.9.0 / 2021-04-11
* remove branch set from constructor

#### 0.8.1 / 2021-04-05
* update assets
* update hooks

#### 0.8.0 / 2021-03-18
* update namespacing
* requires Git Updater

#### 0.7.0 / 2021-03-15 🎂
* add filter `gu_post_api_response_body`
* add filter `gu_get_git_icon_data`
* add filter `gu_fix_repo_slug`
* more tests added

#### 0.6.0 / 2021-03-13
* remove constructor
* update `$auth_required`
* add some tests
* add filter `gu_get_repo_api`
* add filter `gu_post_get_credentials`

#### 0.5.0 / 2021-03-12
* de-anonymize hooks

#### 0.4.1 / 2021-03-10
* refactor `get_api_url_type`
* update `add_endpoints()` for consistency

#### 0.4.0 / 2021-03-10
* add data to `gu_api_repo_type_data`
* add filter `gu_install_remote_install` for remote install
* add filter `gu_api_url_type` for API URL data

#### 0.3.1 / 2021-03-08
* update namespace

#### 0.3.0 / 2021-03-07
* update for core plugin restructuring

#### 0.2.0 / 2021-03-07
* removed the API from GitHub Updater to it's own plugin
* update i18n
