Starting in version 1.0.3 of HybridHunter you can now run a simple update script. On your master cd into the directory you originally cloned HH into and run the following:

```
cd securityonion-saltstack
git pull
sudo bash updatemaster.sh
```

This only needs to be run on the master. If you have a distributed deployment force a highstate on all your connected minions after you ran the update on your master.

```
sudo salt '*' state.highstate
```