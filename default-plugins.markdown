# Default plugins

Each time a provisioning runs ({{vagrant provision}} or {{vagrant up --provision}}), a set of plugins will be installed and activated on each site. (*)

Default plugins to install are:

- debug-bar
- user-switching
- admin-bar-user-switching

You can modify this list or add your own plugins by editing the file {{config/default-plugins}}.

(*) Currently only default sites coming from VVV are supported.
