# vv

vv is a third-party script that automates the creation & deletion of new WordPress sites using Varying Vagrant Vagrants.

It is used internally by [vov script](vov-sh), but you can also run it manually in a terminal (outside of the box). Just go to the VOV base directory and run:

    ./vov vv [<args>]

You can find more information about vv on the [project GitHub page](https://github.com/bradp/vv).

## Useful commands

This is a list of selected commands that I've personally found useful. It might grow over time.

- `./vov vv list`: List names and URLs of all the installed WordPress sites.


## Custom modifications

This script has also been modified for the purposes of VOV:

- When a site is created, vv generates a `vvv-init.sh` file in site root directory that is executed during provisioning. We've added a call to the [`vov_checkout`](vov_checkout) tool, so that every new site comes with the same OTGS assets as the default sites. 
    - This can be disabled by the `--vov-omit-checkout` option.
- Disabled updates of _vv_ as it would overwrite those modifications. Updates will be provided through VOV.
