# Changelog

## 0.1

- First release.

## 0.2

- Created changelog. :)
- Basic Cygwin support (including a Getting started chapter).
- Various improvement of the ./vov script
    - Now fixing permissions of executable files during ./vov init.
    - Various "UX" improvements
    - Fixed several issues like unrecognized $COLOR_YELLOW on OS X, incorrect argument passing when creating site, etc.
    - Sane credentials prompt
    - VOV_VERSION defined
    - All actions that need superuser privileges ask for them at the beginning.
    - Better knowledge of the environment (platform, cpu architecture, project path)
    - Command for creating a symlink to the script (executable from any directory) `./vov install-link`
    - Several "shortcut" commands for invoking vagrant or vv commands.
- vov_checkout
    - Attempt at Git repo support
    - skip resource if destination already exists
    - Fix vov_checkout call for the wp352 site
    - Add possibility to create a "clear" site without running vov_checkout during provisioning (`./vov site create <site-name> --clear`).
- Updated checkout-config.json to use Toolset Starter theme instead of Toolset Bootstrap.
- Added default plugins for all sites: Duplicator, Adminer
- Modifications to the vv tool
    - Fix generation of the vvv-init.sh script
    - Updated to current version from GitHub.
    - Removed update mechanism that could overwrite these modifications.
- Provisioning
    - Also install phpDocumentor on the box.
    - Minor bugs fixed.