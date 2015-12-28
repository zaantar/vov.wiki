# Varying OTGS Vagrants

or... just *VOV!*

This is a fork of VVV ([Varying Vagrants Vagrant](https://github.com/Varying-Vagrant-Vagrants/VVV)) with improvements for OTGS, especially for the purposes of Toolset development. It's a free-time project but I hope it will be beneficial to others, too. 

**Please take time to read this documentation before you start, it will be worth it.**

## Quick links

Be sure to have read the rest of this page before jumping anywhere else.

- [Getting started guide](getting-started)
- [vov sh](vov-sh)
- [Commandline tools](cmdline-tools)
- [Other features](other-modifications)
- [vov_checkout](vov_checkout)
- [Debugging with PhpStorm](debugging)
- [Troubleshooting](troubleshooting)
- [Changelog](changelog)

## So, what is VVV, Vagrant and all this stuff?

Basically, Vagrant is a tool that provides a relatively easy way to automatically create and run a virtual computer on your machine. VVV is a configuration for Vagrant that automatically installs web server and lots of other tools, and installs several WordPress sites on it. 

VVV does most of the heavy lifting... and I would really recommend you to read this nice [Getting Started guide](http://webdevstudios.com/2015/01/14/getting-started-vagrant-vvv-local-development/) to get the general idea about what it can do and what are the benefits.

VOV is built on top of VVV, adding more nice features, tools and improvements. 

## Features

Please keep in mind that this project is very much under development. You can take a look at [list of ideas](ideas) or [issue tracker](https://git.onthegosystems.com/jan/vvv-for-otgs/issues) to see what you can expect. Also, only some selected platforms are supported (I'm working on that).

These features have been added on top of what VVV offers:

- Easy Vagrant re-configuration
    - 32bit architecture support. Now you can (again) run VOV even on a computer with 32bit architecture. 
    - Low memory mode
    - Two CPU core mode
    - Automatic installation of Vagrant plugins
    - You should be required to enter your GIT and SVN credentials only once.
    - All you need to do is run an [init script](vov-sh#init) before you run `vagrant up` for the first time.
- **Checkout/cloning of OTGS plugins and themes from our repositories, automatically, on all sites.** You only need to provide your credentials when running the init script. Everything else is completely automated and be [easily reconfigured](other-modifications).
- A set of [various WordPress sites](site-management) with different versions.
- [Set of pre-installed plugins](default-plugins) from WordPress plugin repository. Easily customizable.
- Easy [creating and deleting](site-management) of WordPress sites.
- Plenty of [tools, scripts and pre-defined bash aliases](cmdline-tools) for those who like to work with command line
- Few other [minor modifications](other-modifications).

VOV has a "central script", called `vov` (lowercase), that allows to very easily perform the most common actions. Be sure to explore it's [wiki page](vov-sh) before you start.

## Requirements

### Operating system

Those OSes listed below have been tested. If you try different platform and it works for you, please be so kind to [report it to me](mailto:jans.s@icanlocalize.com).

- It should without any doubt run on any sane Ubuntu-based OS from 12.04 above
- Windows 8 or 8.1, 32bit or 64bit (via [Cygwin](https://www.cygwin.com/); the solution with PuTTY suggested by VVV will not work well)
- OS X (currently being tested by Kostas)

### Other requirements

- [VVV's requirements](https://github.com/Varying-Vagrant-Vagrants/VVV#software-requirements)
- [VirtualBox](https://www.virtualbox.org/) - Actually, I am not sure about this. VVV also supports VMWare, but I didn't test it. **If you try VMWare, please tell me about it.**
- at least 1GB free RAM (above your usual usage)... or a swapfile and lot of patience.

## Development

You can see what is happening in the [changelog](changelog).

I will be grateful for any ideas, feature requests, suggestions or criticism. Please use [YouTrack VOV project](http://onthegosystems.myjetbrains.com/youtrack/issues/vov) for those. If you are more experienced with Vagrant or specifically VVV and you're making some customizations, consider sharing details about it, so others can profit too. I am also looking for relevant sample content that can be shipped with the box, like for example [Dario's testing CRED forms](https://onthegosystems.myjetbrains.com/youtrack/issue/cred-6).

If you want to get involved more, which will be also highly appreciated, just [ping me](mailto:jan.s@icanlocalize.com).

Also, **this documentation needs improvement**. It is under development as well and sometimes you will find here features that are not ready (or only on the dev branch). Or the opposite, lot of things is still missing here.

### Contributors

People who helped in any way to make VOV a better place to live ;)

> Dario
>
> Konstantinos
>
> Riccardo

Big thanks to you all!

## License, warranties, security notice - please read

This project is released under the [MIT License](http://opensource.org/licenses/MIT), which also means that it comes **without any kind of warranty**.

You should also know that possible security issues (like passwords stored in plaintext) haven't been addressed, so **it is your own responsibility to run VOV in secure environment**.

## Getting started

Continue to [this page](getting-started) for instructions.