# vov

This is a helper script that can control various custom features. Basic usage is to open a terminal, go into profile directory and run:

```bash
./vov <action> [<action-specific-arguments>]
```
    
Available actions are described below.

- [conf](#conf)
- [destroy](#up-halt-suspend-destroy-provision-ssh)
- [halt](#up-halt-suspend-destroy-provision-ssh)
- [init](#init)
- [install-link](#install-link)
- [key](#key)
- [list](#list)
- [morning](#morning)
- [provision](#up-halt-suspend-destroy-provision-ssh)
- [repo](#repo)
- [run](#run)
- [site](#site)
- [ssh](#up-halt-suspend-destroy-provision-ssh)
- [suspend](#up-halt-suspend-destroy-provision-ssh)
- [up](#up-halt-suspend-destroy-provision-ssh)
- [version](#version)
- [v](#v)
- [vv](#vv)

## init

This will modify Vagrant configuration before first run. 

All you need to do is to open a terminal, go into profile directory and run `./vov init`. Then you will be prompted for all the information necessary and after a confirmation the configuration will be saved.

### How to correctly initialize VOV

You need to decide few things when initializing VOV. The script will ask you about those:

1. _Create symlink to this vov script? (strongly recommended)_ - Runs [vov install-link](#install-link).
2. _Do you want to use a 32bit box instead of 64bit?_ - Makes sense on old computers with 32bit architecture (or 64bit without VT-x support).
3. _Activate low-memory mode for the box?_ - This will give significantly less memory to the Vagrant box (384MB instead of 1GB). Use this when you don't have overabundance of free RAM on your machine.
4. _Install Vagrant plugins recommended by VVV?_ - Those are important for VOV to work properly. Choose no only if you already have them (that will save some time). Note for Windows users: It's quite possible that you encounter some trouble here. In that case please ping me. I will be able to update this when I gain more experience.
5. _Should the box have two CPU cores instead of one?_ - If your machine is strong enough and has four CPU cores or more, you should definitely consider this.
6. Then you will be prompted for GIT credentials. You can choose not to enter them by leaving the user names empty. But they are needed for the [vov_checkout](vov_checkout) tool to work. Read it's [documentation](other-modifications#vov_checkout-configuration) if you want to change those credentials later. Note that **for git, you should use your username asit is defined in your [account settings](https://git.onthegosystems.com/profile/account)**.
7. You will have the option to generate a new SSH key for GitLab. See `vov key` for details

### Note: VOVfile

Custom configuration for Vagrant is stored in a VOVfile, which is processed in the same way as [Customfile](https://github.com/Varying-Vagrant-Vagrants/VVV/wiki/Customising-your-Vagrant%27s-attributes-and-parameters). You should not edit it because it may get overwritten if you run the script again. Use Customfile instead, if you need to.

## install-link

```bash
./vov install-link
```

This will create a symbolic link in `/usr/local/bin` leading to this script, so after running this you can invoke it from any path in your system (just type `vov`, not only `./vov` from vov project root).

Tested on Linux and Cygwin.

## up, halt, suspend, destroy, provision, ssh

```bash
./vov destroy [<vagrant-args>]
./vov halt [<vagrant-args>]
./vov provision [<vagrant-args>]
./vov ssh [<vagrant-args>]
./vov suspend [<vagrant-args>]
./vov up [<vagrant-args>]
```

These actions are just the same as `vagrant up`, `vagrant halt`, etc., but with one small pleasant difference. Normally, Vagrant updates the `hosts` file during those actions and that requires (at least on Linux) superuser privileges. When you run these actions, `vov`  will ask for your password (while running the `sudo` command) _at the very beginning_. So you don't have to remember to wait a keep checking if the password prompt is already there.

Additional arguments (`<vagrant-args>`) will be passed directly to Vagrant (useful for `./vov up --provision`).

## list

```bash
./vov list
```

Print a list of all WordPress sites available (their names and URLs).

## morning

```bash
vov morning
```

Start VOV, update repositories in the default site and start a SSH session.

## repo

```bash
./vov repo update <options> [<site-name>|--all]
```

Batch action with repositories. Currently only update is implemented.

This will recursively traverse all directories and look for subversion or git repositories. If a repository is found, it will be updated (`svn up` or `git pull`). You can specify name of a site that should be examined and updated (e.g. `wordpress-trunk`) or `--all`, which will update everything in the `/srv/www` directory. If you don't specify any arguments, the default site (`wordpress-default`) will be updated.

You can also directly run the underlying script [repository_update](https://git.onthegosystems.com/misc/vvv-for-otgs/wikis/other-modifications#repository_update) that is available within the box.

There are few additional options available:

- `--has-root-repository`: Indicate that a single site has a repository in it's root directory. This repository will be updated but it's subdirectories will be processed as well. You don't need to use this option with default sites `wordpress-trunk` and `wordpress-develop`, it will be added automatically.
- `--verbose`: Turn on verbose mode for the underlying `repository_update` script. Use when the update takes too long and you want to know what is going on.
- `--git-branch <branch-name>`: In each git repository where git pull doesn't fail, an attempt to checkout given branch will happen.
- `--no-pull`: Skip the actual git pull command.
- `--no-composer`: Skip running composer update.

## run

```
./vov run '<command>'
```

Execute a command inside the box. Before executing, [bash aliases](cmdline-tools) are loaded, so you can profit from them here as well.

It is safer to enter the command in single quotes so that bash on your local computer doesn't process it in an undesired way (for example, `./vov run ~/something` will actually replace `~` by path to your home directory *on the local machine*, not in the box). This way you can also run more commands at once: `./vov run 'command1; command2'`. 

You might see few errors like `bash: cannot set terminal process group (-1): Inappropriate ioctl for device`, but you can ignore them. They're non-critical bash bugs and I can't do anything about them.

## site

Create or remove a WordPress site in VVV.

### Creating sites

```bash
./vov site create <site-name> [<options>]
```
    
Create a site at `<site-name>.wordpress.dev` using the [vv](vv) utility. Site name must, obviously, contain only characters allowed in a domain name. A summary of actions to be performed shows and user confirmation is required before anything happens.

You can specify additional options:

- `--bundle <bundle-name> <bundle-version>`: This will install chosen version of a specified bundle of assets. See [vov_bundle_checkout] for details.

### Removing sites

```bash
./vov site remove <site-name>
```

Remove the site <site-name> (previously created by `./vov site create <site-name>`) using the vv utility.

Please do not try to remove any predefined site, you might break something.

### Clearing sites

```bash
./vov site clear <site-name>
```

Reset database of the given site, reinstall WordPress and reactivate all the plugins. Very quick command that doesn't ask anything.

### Prepare a site for duplicator package

```bash
vov site duplicate <site-name> <mode> --installer <path-to-installer> --package <path-to-package>
```

Create new a blank site `<site-name>` and upload the duplicator package and installer.php specified by arguments to the root web directory. The site must not already exist.

`<mode>` can be either `dir`, in which case paths to files are expected, or `url` with URLs to the files.

## conf

```bash
./vov conf <setting-name> <setting-value>
```

Change a VOV setting. Currently just few settings related to provisioning optimalization are supported:

- `skip-trunk-site-provisioning` (`0`/`1`) - If set to 1, the wordpress-trunk site will not be updated during provisioning. 
- `skip-develop-site-provisioning` (`0`/`1`) - If set to 1, the wordpress-develop site will not be updated during provisioning.

## key

```bash
./vov key
```

Generate a SSH key for GitLab, that will be automatically included in the box when it is provisioned. The resulting public and private key files will be located in `config/ssh` as `icl_rsa` and `icl_rsa.pub`. If those files already exist, you will be asked if they should be overwritten. You need to go to your [profile settings](https://git.onthegosystems.com/profile/keys) on GitLab and put the content of the `icl_rsa.pub` file there.

Having a working SSH authentication for GitLab is necessary, at least for composer dependencies in Toolset plugins.

## version

```bash
./vov version
```

This will print the VOV version number.

## vv

```bash
./vov vv [<args>]
```

Invoke the [vv](vv) tool with arbitrary arguments. 

Can be very useful when you have the symlink to `./vov` installed, so you can run also `vv` from anywhere. For example, `vov vv list` will immediately produce a list of all sites that you have configured.

## v

```bash
./vov v <command>
```

Pass commands to Vagrant. Same as for the `vv` command, this can be useful if you have the symlink to this script installed.
