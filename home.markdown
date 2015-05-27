# Varying OTGS Vagrants

or... just *VOV!*

This is a fork of Varying Vagrants Vagrant with improvements for OTGS, especially for the purposes of Toolset development. It's a free-time project but I hope it will be beneficial to others, too. 

If you don't know [Varying Vagrant Vagrants](https://github.com/Varying-Vagrant-Vagrants/VVV), you really should get familiar with it before you continue. Here is a nice [Getting Started guide](http://webdevstudios.com/2015/01/14/getting-started-vagrant-vvv-local-development/).

Please keep in mind that this project is very much under development. You can take a look at [list of ideas](ideas) or [issue tracker](https://git.onthegosystems.com/jan/vvv-for-otgs/issues) to see what you can expect. Also, only some selected platforms are supported (I'm working on that).

## Features

These features have been added on top of what VVV offers:

- Easy Vagrant re-configuration
    - 32bit architecture support. Now you can (again) run VOV even on a computer with 32bit architecture. 
    - Low memory mode
    - Two CPU core mode
    - Automatic installation of Vagrant plugins
    - You should be required to enter your GIT and SVN credentials only once.
    - All you need to do is run an [init script](vov-sh) before you run `vagrant up` for the first time.
- **Checkout/cloning of OTGS plugins and themes from our repositories, automatically, on all sites.** You only need to provide your credentials when running the init script. Everything else is completely automated and be [easily reconfigured](other-modifications).
- A set of [various WordPress sites](site-management) with different versions.
- [Set of pre-installed plugins](default-plugins) from WordPress plugin repository. Easily customizable.
- Easy [creating and deleting](site-management) of WordPress sites.
- Plenty of [tools, scripts and pre-defined bash aliases](cmdline-tools) for those who like to work with command line
- Few other [minor modifications](other-modifications).

## Requirements

### Operating system

Those OSes listed below have been tested. If you try different platform and it works for you, please be so kind to [report it to me](mailto:jans.s@icanlocalize.com).

- It should without any doubt run on any sane Ubuntu-based OS from 12.04 above
- Windows 8 or 8.1, 32bit or 64bit

### Other requirements

- [VVV's requirements](https://github.com/Varying-Vagrant-Vagrants/VVV#software-requirements)
- at least 1GB free RAM (above your usual usage)... or a swapfile and lot of patience.

## Development

I will be grateful for any ideas, feature requests, suggestions or criticism. Please use [gitlab's issue tracker](https://git.onthegosystems.com/jan/vvv-for-otgs/issues) for those. If you are more experienced with Vagrant or specifically VVV and you're making some customizations, consider sharing details about it, so others can profit too. I am also looking for relevant sample content that can be shipped with the box, like for example [Dario's testing CRED forms](https://onthegosystems.myjetbrains.com/youtrack/issue/cred-6)

If you want to get involved more, which will be also highly appreciated, just [ping me](mailto:jan.s@icanlocalize.com).

## License, warranties, security notice - please read

This project is released under the [MIT License](http://opensource.org/licenses/MIT), which also means without any kind of warranty.

You should also know that possible security issues (like passwords stored in plaintext) haven't been addressed, so **it is your own responsibility to run VOV in secure environment**.

## Getting started

Continue to [this page](getting-started) for instructions.