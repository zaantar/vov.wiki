# Other modifications

All the other little modifications and hacks that didn't fit anywhere else are mentioned on this page. Of course, this is all built on top of VVV, which is already pretty awesome by itself. So be sure to check [it's documentation](https://github.com/varying-vagrant-vagrants/vvv) too.

## ack

Ack is a tool for full-text search in multiple files. It works like grep, only faster, easier and better. It is definitely worth to checkout it's website [beyondgrep.com](http://beyondgrep.com/) for more information.

In my experience, running ack inside Vagrant box is much slower than doing it on the host computer, but if you can't or don't want to set it up on every computer you work with, this is much better than nothing.

## OTGS certificate

The OTGS certificate (http://onthegosystems.com/cacert.pem) is added during provisioning, so that git doesn't complain when connecting to GitLab repositories.

## repository_update

Script that updates all git or svn repositories in a directory, which is available inside the box.

It recursively traverses given directories and looks for svn or git repositories. When a repo is found, it is updated (`svn up` or `git pull`) and if the update succeeds, it's subdirs are not traversed anymore.

It accepts a list of paths as arguments. If none are provided, current directory is used instead.

## vov_checkout

There is a tool for obtaining WordPress resources like plugins and themes from user-defined repositories. For details, see the [vov_checkout](vov_checkout) page.
