# Getting started

Basically, there are only few simple steps:

1. Install Vagrants and Virtualbox.
2. Clone VOV from this repository.
3. Run VOV initialization script (you can read about it [here](vov-sh#init)).
4. Start the vagrant and watch the magic happening on the terminal. Or just enjoy a cup of coffee (or seven :p) while waiting for it to finish. 

Note that provisioning (= the initial configuration of the Vagrant box) will take longer than [provisioning in VVV](https://github.com/Varying-Vagrant-Vagrants/VVV#the-first-vagrant-up) because there's a lot of additional stuff happening...

## Linux 

1. [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads) (it may also be available as a package, depending on your distribution).
2. [Install Vagrant](https://www.vagrantup.com/downloads.html).
3. Open a terminal and clone this repository to some directory in your computer with following command:
    
    ```bash
    git clone git@git.onthegosystems.com:misc/vvv-for-otgs.git vov
    ```
4. Then prepare the vagrant profile with VOV's initialization wizard:
    
    ```bash
    cd vov
    
    ./vov init
    ```
    You can [read about it here](vov-sh#init).
5. Start the virtual machine.
    
    ```bash
    ./vov up
    ```
    When you run `vov up` with a clean virtual machine, it needs to be provisioned. That might take a while, so please by patient, or better do something else in the meantime.
6. After provisioning you should have a running VOV box. 
7. I strongly recommend to create a link to the `vov` script so you can run it from any path in your system

    `./vov install-link`

    [Details here](https://git.onthegosystems.com/misc/vvv-for-otgs/wikis/vov-sh#install-link).
8. [Now what?](getting-started#now-what)

## OS X

The instructions are same as for Linux. But I haven't had the chance to test this, so please ping me if you try and do (or don't) encounter any problems.

## Windows

Windows users will have it slightly more complicated (well, that shouldn't be surprising :p). You'll need to install Cygwin first, if you haven't got it already.

Again, these instructions sure don't cover all possible scenarios. So, if you encounter any problems or anything seems unclear, please ping me. Of course you should skip steps that you already did earlier.

This worked for me on Windows 8 32bit:

1. [Install Cygwin](https://cygwin.com/install.html). During setup, you need to select the `git` package to be installed (all --> Devel --> git).
2. [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads).
3. [Install Vagrant](https://www.vagrantup.com/downloads.html).
4. Install your certificate for GitLab, if you're using it (copy `id_rsa` and `id_rsa.pub` to `.ssh` directory in your Cygwin home, which is usually something like `C:/cygwin/home/your_username/.ssh`).
5. Set read/write access to `C:/Windows/System32/drivers/etc/hosts` for your user account (open file properties and then follow hints from screenshots below).
6. Clone VOV. Open the Cygwin terminal and run this command:

    `git clone git@git.onthegosystems.com:misc/vvv-for-otgs.git vov`
7. Then prepare the vagrant profile with VOV's initialization wizard:
    
    `cd vov`
    
    `./vov init`
8. Run the first vagrant up:
    
    `./vov up`
9. Now you should have a running Vagrant (VOV) box.
10. I strongly recommend to create a link to the vov script so you can run it from any path in your system

    `./vov install-link`

    [Details here](https://git.onthegosystems.com/misc/vvv-for-otgs/wikis/vov-sh#install-link).

### Hints for setting up file permissions for C:/Windows/System32/drivers/etc/hosts

![etc/hosts permissions 1](https://git.onthegosystems.com/uploads/misc/vvv-for-otgs/616f65b5be/2015-05-20_17_16_01-Program_Manager.png)

![etc/hosts permissions 2](https://git.onthegosystems.com/uploads/misc/vvv-for-otgs/97850db2ee/2015-05-20_17_16_43-Program_Manager.png)

## Now what?
