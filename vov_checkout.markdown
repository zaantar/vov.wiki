# vov_checkout

This is tool for obtaining WordPress resources like plugins and themes from user-defined repositories. Currently supported sources are:

- Subversion repository
- git repository over HTTPS
- Local zip file (dubbed "zip repository")

Resources and possibly other settings are defined in `config/checkout-config.json`.

This tool is supposed to run during provisioning, so you don't need to run it manually.

If the resource contains the composer.json file after checking out, `composer install` will be executed there.

For the resources that are obtained from git repositories via SSH, you need to have the private key already generated and set up. See [vov key](vov-sh#key) command.

## vov_checkout configuration

In case you want to modify the configuration file `config/checkout-config.json`, here's how: It should be a JSON array of objects, where each object has following (string) properties:

- _name_: "Display name" of the resource, just for the purpose of easier understanding and logging.
- _type_: Repository type, allowed values are `svn`, `git` or `zip`.
- _source_: Source of the repository, depends on the type:
    - for Subversion, it should be the whole path to the branch you want to clone, for example `https://www.onthegosystems.com/misc_svn/module_manager/trunk`
    - for git, enter full repository URL. You can use SSH as well as HTTPS protocol.
    - for zip, enter path of the zip file relative to `/vagrant/config/checkout-zipfiles`
- _credentials_: Which credentials should be used. This value should be name of a file inside `config/checkout-credentials`. That file should contain user name on the first line and password on the second line.
    - This is ignored for zip repository. 
    - Note that **for git, you should use your username as it is defined in your [account settings](https://git.onthegosystems.com/profile/account)**. 
    - If you're writing credentials manually, be careful about extra spaces and for git (only) [escape all special characters](https://en.wikipedia.org/wiki/Percent-encoding) (so if you decide to login with your e-mail address, instead of `jan.s@icanlocalize.com` you should write `jan.s%40icanlocalize.com`).
- _destination_: Path relative to WordPress root, where this resource should be put. It must not start with a slash. For example, for WPML you can enter `wp-content/plugins/sitepress-multilingual-cms`.
    - This is ignored for zip repository. 
- _afterwards_: Bash command to execute after this resource is processed. You can use it for example to activate the plugin you just checked out with wp-cli. However, remember that this command will be run as root.
- _asset_type_: Only for the zip repository. Type of the asset defining how it will be installed. Currently `plugin` and `theme` are supported.