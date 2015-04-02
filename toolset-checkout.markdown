These are notes about the [toolset checkout tool](https://bitbucket.org/riccardos/builder/overview) created by Riccardo. They will get organized over time.

Usage:

In the Vagrant box, go to the builder directory {{/vagrant/externals/riccardos-builder/}} and run: 

    grunt --path=/path/to/wordpress

The tool directory contains:

- Gruntfile.js -> task runner
- package.json -> config file with remote urls and local working dir definition
- node_modules -> the folder with all the dependencies

If you don't have Grunt installed, you can install it with npm running:

    npm install -g grunt --save-dev

## In case of errors

For what I see the script is working but at some point something nasty happens - maybe writing permissions on one of the dirs - to prevent the execution to stop use:

    grunt —path=. —force

This will prevent the script to stop, please if you use this argument check the log in the console and if there’s something wrong in one of the dirs fix the permissions of run a manual checkout.

The script is very rough and not the perfect automation I know, but at least it prevents doing the checkout operation manually for every repo.

## Extending

If you want to add other repos you just need to edit the package.json file and add elements to the repos array:
