# Other features

All the other little modifications and hacks that didn't fit anywhere else are mentioned on this page. Of course, this is all built on top of VVV, which is already pretty awesome by itself. So be sure to check [it's documentation](https://github.com/varying-vagrant-vagrants/vvv) too.

## ack

Ack is a tool for full-text search in multiple files. It works like grep, only faster, easier and better. It is definitely worth to checkout it's website [beyondgrep.com](http://beyondgrep.com/) for more information.

In my experience, running ack inside Vagrant box is much slower than doing it on the host computer, but if you can't or don't want to set it up on every computer you work with, this is much better than nothing.

## OTGS certificate

The OTGS certificate (http://onthegosystems.com/cacert.pem) is added during provisioning, so that git doesn't complain when connecting to GitLab repositories.

## repository_update

Script that updates all git or svn repositories in a directory, which is available inside the box.

    repository_update [OPTIONS] [PATH]...

Based on the svnup utility from Dylon Edwards.

This script recursively traverses given directories and looks for svn or git repositories. When a repository is found, it is updated (svn up or git pull) if the update succeeds, it's subdirs are not traversed anymore.

It accepts some options and a list of paths as arguments. Anything that's not a valid option or it's argument is considered to be a path. If no paths are provided, current directory is used instead.

Options:

- `--ignore-repository <repository-path>`: Given path will be handled as a normal path (e.g. it's subdirectories will be processed)
- `--only-subdirs`: Apply `--ignore-repository` on each of root paths.
- `--verbose`: Turn on verbose output.
- `--git-branch <branch-name>`: In each git repository where git pull doesn't fail, an attempt to checkout given branch will happen.
- `--no-pull`: Skip the actual git pull command.
- `--no-composer`: Skip running composer update.
- `--`: Every argument after this will be considered a path.

## vov_checkout

There is a tool for obtaining WordPress resources like plugins and themes from user-defined repositories. For details, see the [vov_checkout](vov_checkout) page.

## phpDocumentor

[phpDocumentor](http://www.phpdoc.org/) is a (commandline) tool for analyzing PHP source code and generating documention from your comments. The project page contains exhaustive documentation and demos, so I am going to list only few example commands here.

```bash
# This should be run inside VOV.
# Generate documentation for Views in docs/wp-views directory.
cd /srv/www/wordpress-default/wp-content/plugins
mkdir -p /vagrant/docs/wp-views
phpdoc -d "./wp-views" -t "/vagrant/docs/wp-views"
```

## VOV WP-CLI Extensions

This is a plugin installed during provisioning to all sites. As it's name suggests, it extends WP-CLI by custom `vov` comand. See [plugin wiki page](https://git.onthegosystems.com/jan/vov-wp-cli-extensions/wikis/home) for details.

## git-flow

Read about the [Git Flow branching model](http://nvie.com/posts/a-successful-git-branching-model/) that is used as [Toolset development workflow](https://www.evernote.com/shard/s286/sh/954894fe-1d4d-4950-b3d0-a1f6bcc25498/36aaae17ee0a505c).

## myrepos

You have a lot of version control repositories. Sometimes you want to update them all at once. Or push out all your local changes. You use special command lines in some repositories to implement specific workflows. Myrepos provides a `mr` command, which is a tool to manage all your version control repositories. [Read more...](https://myrepos.branchable.com/)

## PHP 5.6

VOV and VVV both come with PHP 5.5.9 installed. If you need to upgrade to PHP 5.6 there is a simple series of commands you can issue to do that easily:

```vov ssh
sudo add-apt-repository ppa:ondrej/php5-5.6
sudo apt-get update
sudo apt-get install php5```

I got it from this page:
https://www.dev-metal.com/install-setup-php-5-6-ubuntu-14-04-lts/

The problem is that xdebug stops working.
You can get it back with:

```sudo apt-get install php5-xdebug```

