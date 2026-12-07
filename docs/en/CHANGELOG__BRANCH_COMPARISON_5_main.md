# Breaking changes: 5 -> main

Compared: `5` (b869a84) -> `main` (ab683dd), generated 2026-12-07.

## Summary

The only breaking change is in `composer.json`: the module now requires Silverstripe CMS 6 and framework 6.3.10 or newer, so it no longer installs on Silverstripe 4 or 5.

## Breaking changes

### Composer

- `silverstripe/recipe-cms` changed from `^4.0 || ^5.0` to `^6.0`. Sites on Silverstripe 4 or 5 can no longer install this branch. Upgrade the project to Silverstripe CMS 6 first, or stay on branch `5`.
- `silverstripe/framework` is now required explicitly with `^6.3.10`. The project must run framework 6.3.10 or newer. Run `composer update` to pick it up.
