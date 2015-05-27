# vov sh

This is a helper script that can control various custom features. Basic usage is to open a terminal, go into profile directory and run:

    ./vov <action> [<action-specific-arguments>]
    
Available actions are `init` and `site`, described below.

## init

This will modify Vagrant configuration before first run. Currently it only allows you to change the used Vagrant box from 64bit to 32bit version, so you can use it even on old computers with 32bit architecture (or without VT-x support).

All you need to do is to open a terminal, go into profile directory and run `./vov`. Then you will be prompted for all the information necessary and after a confirmation the configuration will be saved.

**Note: VOVfile**

Custom configuration is stored in a VOVfile, which is processed in the same way as [Customfile](https://github.com/Varying-Vagrant-Vagrants/VVV/wiki/Customising-your-Vagrant%27s-attributes-and-parameters). You should not edit it because it may get overwritten if you run the script again. Use Customfile instead, if you need to.

## site

Create or remove a WordPress site in VVV.

### Creating sites

    ./vov site create <site-name> [<options>]
    
Create a site at {{<site-name>.wordpress.dev}} using the [vv] utility. Site name must, obviously, contain only characters allowed in a domain name. A summary of actions to be performed shows and user confirmation is required before anything happens.

You can specify additional options:

- `--bundle <bundle-name> <bundle-version>`: This will install chosen version of a specified bundle of assets. See [vov_bundle_checkout] for details.

### Removing sites

    ./vov site remove <site-name>
    
Not implemented yet.
