# Commandline tools

If you prefer to work with command line, you might appreciate a collection of [bash aliases](http://en.wikipedia.org/wiki/Alias_%28command%29) and various tools already set up in the Vagrant box. 

You can find the definitions of aliases in `config/bash_aliases`, but most of them is described here.

As mentioned above, **those commands are available inside the box**, to which you can connect via the [vov ssh](vov-sh#up-halt-suspend-destroy-provision-ssh) command.

## Basic linux shortcuts

- `nw` - shortcut for `nano -w`; Nano is a simple terminal text editor, very useful at times. You can read about it [here](http://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/).
- `syslog` - show the end of syslog (`/var/log/syslog` as on all Ubuntu machines) and keep updating it when new log entries appear.
- `ll` - shortcut for `ls -la`, listing all files in working directory, each on a new line and with information like size, ownership and permissions.
- `..` and `...` - shortcuts for moving to working directory parent and parent's parent.
- `path` - print contents of the `PATH` variable in human-readable form.
- `chmodr` and `chownr` - shortcuts for `chmod -R` and `chown -R` for recursively applying changes of file permissions and ownership.

## Other commands

- `ack` - the [ack-grep tool](other-modifications).
- `svndiff` - colourized subversion diff output.
- `svnlog` - first fifty lines of subversion log.
- `cu` - shortcut for `composer update --no-autoloader`
- `mr` - the [myrepos tool](other-modifications).

## WordPress stuff

- `wp_content_dir` - prints the absolute path of wp-content when it is run from any place where wp-cli recognizes a WordPress install.
- `wp_plugins_dir` - prints the absolute path of plugins directory.

## Favourite directories

- `cdwp` - go to the root directory of default site (`http://local.wordpress.dev`).
- `cdp` - from any WordPress root directory, go to the plugin directory.
- `cdt` - from any WordPress root directory, go to the themes directory.
- `cdwpp` - `cdwp` and then `cdp`
    - `cdv` - `cdwpp` and then go to Views plugin directory.
    - `cdl` - `cdwpp` and then go to Layouts plugin directory

## Toolset stuff

Those commands must be run within a scope of a WordPress install. They depend almost entirely on wp-cli, so wherever that works, they work too. That means any subdirectory under WordPress root directory or under directory with a `wp-cli.yml` file.

- `toolset_activate` - tries to activate all toolset plugins (Types, Views, CRED, Layouts, Access, Module Manager). Works only if they are in default directories.
- `views_embedded` - disables Views, moves it's `embedded` subdirectory into plugins dir and renames it to `embedded-views`. Then it activates it as a plugin. Note that this needs Views to be in standard directory (`wp-content/plugins/wp-views`) and that it can do very weird things to your IDE.
- `views_full` - opposite of the command above: Deactivate `embedded-views` plugin and move it back to `wp-views/embedded`, then activate the full Views plugin.
- `types_embedded` - Enable embedded version Types in `embedded-types` plugin directory.
- `types_full` - Return back to full Types version.
- Few other tools are described on the page [Other modifications](other-modifications).
