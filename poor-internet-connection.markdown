# Working with VOV on poor internet connection

Please [ping me](mailto:jan.s@icanlocalize.com) if you need to use information on this page.

## Obtain Vagrant box manually

This is something to do when you get to the point of running `vov up` but Vagrant fails to download the box.

1. Download the box by any means neccessary from here: https://atlas.hashicorp.com/ubuntu/boxes/trusty64/versions/14.04/providers/virtualbox.box
2. `vov v box add ubuntu/trusty64 /path/to/vagrant-box.box`
3. Then you should be able to proceed with a normal `vov up`

Source: [SO](http://stackoverflow.com/questions/28399324/download-vagrant-box-file-locally-from-atlas-and-configuring-it)