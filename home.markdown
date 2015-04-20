# Varying OTGS Vagrants

or... just *VOV!*

This is a fork of Varying Vagrants Vagrant with improvements for OTGS, especially for the purposes of Toolset development. It's a free-time project but I hope it will be beneficial to others, too. 

If you don't know [Varying Vagrant Vagrants](https://github.com/Varying-Vagrant-Vagrants/VVV), you really should get familiar with it before you continue. Here is a nice [Getting Started guide](http://webdevstudios.com/2015/01/14/getting-started-vagrant-vvv-local-development/).

Please keep in mind that this project is very much under development. You can take a look at [list of ideas](ideas) or [issue tracker](https://git.onthegosystems.com/jan/vvv-for-otgs/issues) to see what you can expect. Also, currently only Linux is really supported, but that will hopefully change as I gain more experience (and access to OS X at some point in the future).

## Features

These features have been added on top of what VVV offers:

- Easy 32bit architecture support and few other tweaks. Now you can (again) run VOV even on a computer with 32bit architecture. All you need to do is run an [init script](vov-sh) before you run `vagrant up` for the first time.
- A set of [various WordPress sites](site-management) with different versions.
- [Set of pre-installed plugins](default-plugins) from WordPress plugin repository. Easily customizable.
- **Checkout/cloning of OTGS plugins and themes from our repositories, automatically, on all sites.** You only need to provide your credentials when running the init script. Everything else is completely automated and be [easily reconfigured](other-modifications).
- Easy [creating and deleting](site-management) of WordPress sites.
- For those who like to work with command line, there is a plenty of [pre-defined bash aliases and other tools](cmdline-tools).
- Few other [minor modifications](other-modifications).

## Requirements

Not sure exactly, this will be determined in the future. It should without any doubt run on any sane Ubuntu-based OS from 12.04 above (that's what I've tested). If you try different platform and it works for you, please be so kind to [report it to me](mailto:jans.s@icanlocalize.com).

- *nix
- bash
- [VVV's requirements](https://github.com/Varying-Vagrant-Vagrants/VVV#software-requirements)
- at least 1GB free RAM (above your usual usage)... or a swapfile and lot of patience.

## Development

I will be grateful for any ideas, feature requests, suggestions or criticism. Please use [gitlab's issue tracker](https://git.onthegosystems.com/jan/vvv-for-otgs/issues) for those. If you are more experienced with Vagrant or specifically VVV and you're making some customizations, consider sharing details about it, so others can profit too. I am also looking for relevant sample content that can be shipped with the box, like for example [Dario's testing CRED forms](https://onthegosystems.myjetbrains.com/youtrack/issue/cred-6)

If you want to get involved more, which will be also highly appreciated, just [ping me](mailto:jan.s@icanlocalize.com).

## Getting started

Once you have the requirements fulfilled,

1. Open a terminal and clone this repository to some directory in your computer with following command:
    
    `git clone git@git.onthegosystems.com:misc/vvv-for-otgs.git vov`
2. Then prepare the vagrant profile with VOV's initialization wizard:
    
    `cd vov`
    
    `./vov init`
3. Run the [first vagrant up](https://github.com/Varying-Vagrant-Vagrants/VVV#the-first-vagrant-up) and enjoy a cup of coffee or seven while waiting for it to finish. Note that you may get prompted for user password shortly after this process start (at some point between the first and the second cup of coffee). This will take longer than starting up VVV because there's a lot of additional stuff happening...
    
    `vagrant up`
4. Now you should have a running Vagrant (VOV) box.
