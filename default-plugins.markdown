# Default plugins

Each time a provisioning is executed (`vagrant provision` or `vagrant up --provision`), a set of plugins will be installed and activated on each site. (*)

Default plugins to install are:

- [Debug Bar](https://wordpress.org/plugins/debug-bar/)
- [User Switching](https://wordpress.org/plugins/user-switching/)
- [Admin Bar User Switching](https://wordpress.org/plugins/admin-bar-user-switching/)

You can modify this list or add your own plugins by editing the file `config/default-plugins`.

(*) Currently only [some of the default sites](site-management) are supported.
