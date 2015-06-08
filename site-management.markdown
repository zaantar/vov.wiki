# Site management

Under construction.

## Available sites

When you start using VOV, you will get several pre-defined sites available right away.


Site name         | URL                              | Path in `/srv/www` | Description
------------------|----------------------------------|--------------------|-------------------
vvv.dev           | http://vvv.dev                   | default            | This is a VVV dashboard with links to phpMyAdmin, PHP info, other tools and some of the pre-defined sites.
wordpress-default | http://local.wordpress.dev       | wordpress-default  | WordPress stable
wordpress-trunk   | http://local.wordpress-trunk.dev | wordpress-trunk    | WordPress trunk
wordpress-develop | http://src.wordpress-develop.dev and http://buils.wordpress-develop.dev | wordpress-develop |  trunk WordPress development files
wp341             | http://wp341.wordpress.dev       | wp341              |
wp352             | http://wp352.wordpress.dev       | wp352              |


## Adding and removing sites

You can easily add and remove other sites through the [vov site](vov-sh#site) command or achieve more complex tasks through the [embedded vv tool](vov-sh#vv).

Please do not try to remove any predefined site, you might break something.

## Credentials

Login           | Username         | Password
----------------|------------------|---------------
WordPress admin | admin            | password
MySQL user      | wp               | wp
MySQL root      | root             | root 