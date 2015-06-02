# vov_checkout

This is tool for obtaining WordPress resources like plugins and themes from user-defined repositories. Currently SSH and GIT over HTTPS are supported. Resources and possibly other settings are defined in `config/checkout-config.json`.

This tool is supposed to run during provisioning, so you don't need to run it manually.

## vov_checkout configuration

In case you want to modify the configuration file `config/checkout-config.json`, here's how: It should be a JSON array of objects, where each object has following (string) properties:

- _name_: "Display name" of the resource, just for the purpose of easier understanding and logging.
- _type_: Repository type, allowed values are "svn" or "git".
- _source_: Source of the repository, depends on the type:
    - for Subversion, it should be the whole path to the branch you want to clone, for example `https://www.onthegosystems.com/misc_svn/module_manager/trunk`
    - for git, enter repository URL, but *without the `https://`*, like this: `git.onthegosystems.com/misc/vvv-for-otgs.git`
- _credentials_: Which credentials should be used. This value should be name of a file inside `config/checkout-credentials`. That file should contain user name on the first line and password on the second line. Note that **for git, you should use your username asit is defined in your [account settings](https://git.onthegosystems.com/profile/account)**. If you're writing credentials manually, be careful about extra spaces and for git (only) [escape all special characters](https://en.wikipedia.org/wiki/Percent-encoding) (so if you decide to login with your e-mail address, instead of `jan.s@icanlocalize.com` you should write `jan.s%40icanlocalize.com`).
- _destination_: Path relative to WordPress root, where this resource should be put. It must not start with a slash. For example, for WPML you can enter `wp-content/plugins/sitepress-multilingual-cms`.
- _afterwards_: Bash command to execute after this resource is processed. You can use it for example to activate the plugin you just checked out with wp-cli. However, remember that this command will be run as root.
