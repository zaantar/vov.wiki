# VVV for OTGS

This is a fork of Varying Vagrants Vagrant with improvements for OTGS, especially for the purposes of Toolset development. It's a free-time project but I hope it will be beneficial to others. 

If you don't know [Varying Vagrant Vagrants](https://github.com/Varying-Vagrant-Vagrants/VVV), you really should get familiar with it before you continue. Here is a nice [Getting Started guide](http://webdevstudios.com/2015/01/14/getting-started-vagrant-vvv-local-development/).

This project is under development, not ready to be used yet. For now you can look at [list of ideas](ideas) to see what you can expect. Also, currently only Linux is supported, but that will hopefully change as I gain more experience.

## Features

These features have been added on top of what VVV offers:

- **32bit architecture support.** Now you can (again) run VVV even on a computer with 32bit architecture. All you need to do is run an [init script](otgs-sh) before you run `vagrant up` for the first time.
- A set of [various WordPress sites](site-list) with different versions.
- Easy creating and deleting of WordPress sites.
- [Set of pre-installed plugins](default-plugins) from WordPress plugin repository. Easily customizable.
- For those who like to work with command line, there is a plenty of [pre-defined bash aliases](bash-aliases).
- Few other [minor modifications](other-modifications).

## Requirements

To be determined.

- linux?
- bash
- VVV's requirements
- at least 1GB free RAM (above your usual usage)... or a swapfile and lot of patience.

## Development

I will be grateful for any ideas, feature requests, suggestions or criticism. Please use gitlab's issue tracker for those. If you are more experienced with Vagrant or specifically VVV and you're making some customizations, consider sharing details about it, so others can profit too.

If you want to get involved more, which will be also highly appreciated, just [ping me](mailto:jan.s@icanlocalize.com).

## Getting started

1. Open a terminal and clone this repository to some directory in your computer.
    
    `git clone ... vvv-for-otgs`
2. Prepare the vagrant profile with our initialization wizard.
    
    `cd vvv-for-otgs`
    
    `./otgs.sh init`
3. Run the [first vagrant up]() and enjoy a coffee or three while waiting for it to finish. Note that you may get prompted for user password shortly after this process start (at some point between the first and the second cup).
    
    `vagrant up`
4. Now you should have a running Vagrant box.
