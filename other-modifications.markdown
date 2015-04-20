# Other modifications

All the other little modifications and hacks that didn't fit anywhere else are mentioned on this page. Of course, this is all built on top of VVV, which is already pretty awesome by itself. So be sure to check [it's documentation](https://github.com/varying-vagrant-vagrants/vvv) too.

## ack

Ack is a tool for full-text search in multiple files. It works like grep, only faster, easier and better. It is definitely worth to checkout it's website [beyondgrep.com](http://beyondgrep.com/) for more information.

In my experience, running ack inside Vagrant box is much slower than doing it on the host computer, but if you can't or don't want to set it up on every computer you work with, this is much better than nothing.

## OTGS certificate

The OTGS certificate (http://onthegosystems.com/cacert.pem) is added during provisioning, so that git doesn't complain when connecting to GitLab repositories.

## vov_checkout

There is a tool for obtaining WordPress resources like plugins and themes from user-defined repositories. Currently SSH and GIT over HTTPS are supported. Resources and possibly other settings are defined in `config/checkout-config.json`.

This tool is supposed to run during provisioning, so you don't need to run it manually.

### vov_checkout configuration

In case you want to modify the configuration file `config/checkout-config.json`, here's how: It should be a JSON array of objects, where each object has following properties:

- _name_: 
- type
- source
- credentials
- destination