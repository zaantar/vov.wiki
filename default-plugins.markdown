# Default plugins

Each time a provisioning is executed (`vagrant provision` or `vagrant up --provision`), a set of plugins will be installed and activated on each site. (*)

Default plugins to install are:

- [Debug Bar](https://wordpress.org/plugins/debug-bar/) (Get notified about errors even without open browser console)
- [User Switching](https://wordpress.org/plugins/user-switching/) (Act as a different user and then switch back)
- [Admin Bar User Switching](https://wordpress.org/plugins/admin-bar-user-switching/) 
- [Duplicator](https://wordpress.org/plugins/duplicator/) (We all know this one)
- [Adminer](https://wordpress.org/plugins/adminer/) (In WP admin, go to Tools --> Adminer for very quick access to that particular WordPress database; See [Adminer documentation](http://www.adminer.org/en/))

You can modify this list or add your own plugins by editing the file `config/default-plugins`.

(*) Currently only [some of the default sites](site-management) are supported.
