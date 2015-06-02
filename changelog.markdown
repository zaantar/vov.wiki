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
    - Add possibility to create a "clear" site without running vov_checkout during provisioning (`./vov site create <site-name> --clear`).
    - Implemented `vov run` command to quickly execute commands within the box
- vov_checkout
    - Attempt at Git repo support
    - skip resource if destination already exists
    - Fix vov_checkout call for the wp352 site
- Updated checkout-config.json to use Toolset Starter theme instead of Toolset Bootstrap.
- Added default plugins for all sites: Duplicator, Adminer
- Modifications to the vv tool
    - Fix generation of the vvv-init.sh script
    - Updated to current version from GitHub.
    - Removed update mechanism that could overwrite these modifications.
- Provisioning
    - Also install phpDocumentor on the box.
    - Minor bugs fixed.
- Added `types_full` and `types_embedded` commands for switching between embedded and full version of Types. Details [here](https://git.onthegosystems.com/misc/vvv-for-otgs/wikis/cmdline-tools#toolset-stuff).
- Solved issues with SVN credentials storing
- Implemented tool for recursive repository updating, based on [Dario's idea](https://onthegosystems.myjetbrains.com/youtrack/issue/oursystem-401#comment=102-36484) (`vov repo update` and `repository_update`)
- Lots of cosmetic improvements.
- Started a contributors list on the Home page.