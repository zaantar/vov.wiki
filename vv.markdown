# vv

vv is a third-party script that automates the creation & deletion of new WordPress sites using Varying Vagrant Vagrants.

It is used internally by [vov-sh], but you can also run it manually in a terminal (outside of the box). Just go to the VOV base directory and run:

    externals/vv/vv

You can find more information about vv on the [project GitHub page](https://github.com/bradp/vv).

## Custom modifications

This script has also been modified for the purposes of VOV:

- When a site is created, vv generates a `vvv-init.sh` file in site root directory that is executed during provisioning. We've added a call to the [`vov_checkout`](vov_checkout) tool, so that every new site comes with the same OTGS assets as the default sites.
- Disabled automatic update of _vv_ as it would overwrite those modifications. Updates will be provided through VOV.
