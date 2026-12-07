# CHANGELOG for fileutils

This file is used to list changes made in each version of the COOKBOOK_NAME
cookbook.

## [2.1.19](https://github.com/sous-chefs/fileutils/compare/v2.1.18...v2.1.19) (2026-12-07)


### Bug Fixes

* **ci:** grant PR title validation access ([054aec1](https://github.com/sous-chefs/fileutils/commit/054aec168bd36b71b2b419a5b2fa06fe3d2640ec))

## [2.1.18](https://github.com/sous-chefs/fileutils/compare/v2.1.17...v2.1.18) (2025-10-30)


### Bug Fixes

* Add version to testutils metadata.rb ([#48](https://github.com/sous-chefs/fileutils/issues/48)) ([6713bfc](https://github.com/sous-chefs/fileutils/commit/6713bfc207cac84da81e800c6f915486670796ec))
* **ci:** Update workflows to use release pipeline ([#45](https://github.com/sous-chefs/fileutils/issues/45)) ([f5b6ec4](https://github.com/sous-chefs/fileutils/commit/f5b6ec4890947e5c9cd92150c80e6f2f89453829))

## [2.1.17](https://github.com/sous-chefs/fileutils/compare/2.1.16...v2.1.17) (2025-10-15)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#45](https://github.com/sous-chefs/fileutils/issues/45)) ([f5b6ec4](https://github.com/sous-chefs/fileutils/commit/f5b6ec4890947e5c9cd92150c80e6f2f89453829))

## 2.1.12 - *2023-11-01*

* Update Platforms

## 2.1.11 - *2023-10-31*

* Fix markdown errors
* Update standardfiles

## 2.1.5 - *2023-03-02*

* Standardise files with files in sous-chefs/repo-management

## 2.1.4 - *2023-02-15*

* Standardise files with files in sous-chefs/repo-management

## 2.1.3 - *2023-02-15*

* Replace delivery with reusable GitHub workflows
* Configure Renovate

## 2.1.2 - *2023-02-14*

* Remove delivery folder

## 2.0.0 - *2021-05-24*

* resolved cookstyle error: libraries/delete_help.rb:11:32 convention: `Style/ExpandPathArguments`
* resolved cookstyle error: spec/unit/libraries/dir_spec.rb:1:9 convention: `Style/RedundantFileExtensionInRequire`
* support Chef 17
* minimum Chef version is 15.3

## 1.4.0 (2020-07-31)

* Add rspec testing to the github actions
* Add integration testing to the github actions
* resolved cookstyle error: resources/default.rb:12:1 refactor: `ChefStyle/TrueClassFalseClassResourceProperties`
* resolved cookstyle error: resources/default.rb:13:1 refactor: `ChefStyle/TrueClassFalseClassResourceProperties`
* resolved cookstyle error: resources/default.rb:30:1 refactor: `ChefStyle/TrueClassFalseClassResourceProperties`
* resolved cookstyle error: resources/default.rb:31:1 refactor: `ChefStyle/TrueClassFalseClassResourceProperties`
* resolved cookstyle error: resources/default.rb:32:1 refactor: `ChefStyle/TrueClassFalseClassResourceProperties`
* resolved cookstyle error: resources/default.rb:35:1 refactor: `ChefStyle/TrueClassFalseClassResourceProperties`

## 1.3.0

* Try to treat the mode settings for files and groups more consistently.
* Allow numeric and string settings for mode values
* Cookstyle updates

## 1.2.0

* Add a quite option to turn off the detail output from file changes and deletes

## 1.1.7

* Change the cookbook description

## 1.1.6

* Fix setting the gid and uid

## 1.1.5

* Add Travis tests

## 1.1.4

* Add contributers and testing files.
* metadata changes to pass quality metrics

## 1.1.3

* Apache license in metadata

## 1.1.2

* Minor clean up, add author

## 1.1.0

* Clean up what recursive means

## 1.0.2

* Support chefci (now being sent to internal supermarket via chefci)

## 1.0.1

* Fix boundary condition bugs

## 1.0.0

* Initial version
