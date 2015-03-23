# init.sh

This is an initialization script that can modify Vagrant configuration before first run. Currently it only allows you to change the used Vagrant box from 64bit to 32bit version, so you can use it even on old computers with 32bit architecture (or without VT-x support).

All you need to do is to open a terminal, go into profile directory and run `./init.sh`. Then you will be prompted for all the information necessary and after a confirmation the configuration will be saved.

## OTGSfile

Custom configuration is stored in an OTGSfile, which is processed in the same way as [Customfile](https://github.com/Varying-Vagrant-Vagrants/VVV/wiki/Customising-your-Vagrant%27s-attributes-and-parameters). You should not edit it because it may get overwritten if you run the script again. Use Customfile instead, if you need to.