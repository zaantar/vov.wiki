# Changelog

## 0.3

### Features

- repo_update script and `vov repo update` command now accept more arguments.
- Add git-flow package.
- Update checkout configuration
    - Use SSH git repos for Toolset plugins.
    - Run composer after checking out Toolset plugins.
    - Don't try to run composer in Module Manager
    - Don't activate the toolset starter theme.
    - Add Konrad's WordPress-Plugin-Git-Branches-Info.
    - Add VOV WP-CLI Extensions plugin.
- Add 'cu' bash alias for composer update.
- Introduce the "vov key" command and use the icl_rsa SSL certificate.
- Add SSL config directory and config file.
- Introduce the "vov site clear" command for resetting site's database.
- Implement "vov conf" for provisioning shell script configuration.
- Introduce the shortcut command "vov morning".
- Introduce the command "vov site duplicate".

### Improvements

- Speed-up: Parallel installation of default WordPress plugins in vov_checkout
- Speed-up: Do not run apt-get upgrade during provisioning.
- Speed-up: In vov_provision, skip installing default plugins if their directories already exist. Saves a lot of time.
- Run "after checkout" commands in vov_provision inside the resource destination directory.
- Remove SVN support from vov init.
- Ask user if they want to run "vov key" during "vov init".
- Run composer update in repository_update script.
- Change configuration for git core.autocrlf as per Andrea's recommendation.
- Add known_hosts file with gitlab to ssh configuration.
- Include "vov install-link" within "vov init".
- Add git push.default configuration to provisioning.

### Bugfixes

- cygwin and OSX compatibility issues.
- In repository_update, force svn interactive mode because login credentials need to be entered on the first run.
- During provisioning fix execute permissions in homebin.
- Fix warnings in provision.sh.
- Update SSH config with port to connect to git.onthegosystems.com.
- Fix git configuration during provisioning - wrong user.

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

## 0.1

- First release.