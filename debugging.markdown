# Debugging VOV with PHPStorm

It turns out that setting up xDebug to work with PHPStorm in VOV is really easy, plus we already have a nice screencast that covers most of the things you need to do. But first things first:

## 1. Prepare VOV 

Login to your VOV box via `vov ssh`. Once you're there, run `xdebug_on`, which is a script already provided by VVV.

Note: If you keep seeing error messages like

> XDebug could not open the remote debug file '/tmp/xdebug-remote.log'.

you can get rid of them easily by running this command inside the box:

```bash
sudo chmod a+w /tmp/xdebug-remote.log
```

## 2. Setup PHPStorm

See [this screencast](https://www.youtube.com/watch?v=EsL6mAFEsvY) for complete setup guide.

If you wish, there are more [resources on VVV wiki page](https://github.com/Varying-Vagrant-Vagrants/VVV/wiki/Code-Debugging).