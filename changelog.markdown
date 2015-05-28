# Changelog

## 0.1

- First release.

## 0.2

- Basic Cygwin support (including a Getting started chapter).
- Various improvement of the ./vov script
    - Now fixing permissions of executable files during ./vov init.
    - Various "UX" improvements
    - Fixed several issues like unrecognized $COLOR_YELLOW on OS X, incorrect argument passing when creating site, etc.
    - Sane credentials prompt
    - VOV_VERSION
    - All actions that need superuser privileges ask for them at the beginning.
    - Better knowledge of the environment (platform, cpu architecture)
- vov_checkout
    - Attempt at Git repo support
    - skip resource if destination already exists
    - Fix vov_checkout call for the wp352 site
- Updated checkout-config.json to use Toolset Starter theme instead of Toolset Bootstrap.
- Added default plugins for all sites: Duplicator, Adminer
- Modifications to the vv tool
    - disable automatic update
    - fix generation of the vvv-init.sh script
    - update to current version from github
- Provisioning
	- Also install phpDocumentor on the box.
