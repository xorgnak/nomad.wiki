
# FEATURES

Nomad provides a simple, lightweight, qr-code focused user promotion tool with integrated user classification, ranking, certification, and management across the network built for running teams.

* nginx configured to proxy remote devices and host a local web frontend along with one or more top level domains.
* tor hidden services.
* real-time audio operator mode.

## QUICKSTART
### before
`git clone https://github.com/xorgnak/nomad && cd nomad`
### local network
`./nomad.sh install`
### cloud
`export DOMAINS='example1.com example2.com'; ./nomad.sh install`

### installer stages
0. normalize: handle a basic set of system requirements to allow the installation to proceed.
1. raspi-config: set device hostname, password, enable ssh access, and configure locale.
2. packages: install system packages.
3. extras: install and configure other system tools.
4. update: update local config files to run the nomad instance.
5. reboot: reboot the system for the changes to take effect.

### usage
Let's assume you set you devices' hostname to 'hostname' and your network gives it an IP address of 10.0.0.2, how do you access it?

#### op
in a terminal on the same network: `ssh pi@hostname.local` OR `ssh pi@10.0.0.2`

##### start an operator session
`op`

##### create a user
`Ctrl-a 1` to change focus to the nomad client, then `LOGINS['pi'] = 'webpassword'`

#### web app
in a browser on the same network: `http://hostname.local` OR `http://10.0.0.2`


## LEVELS
0. solo: recognize and interact with brand and network badges.
1. influencer: manage content and award titles.
2. ambassador: send network invites to a zone.
3. manager: administer a waypoint within a zone.
4. agent: administer zones.
5. operator: create and administer contests.
6. owner: override everything.
7. dev: you own the box, therefore it is yours.

## OP MODE
![screen instance running nomad in op mode](https://github.com/xorgnak/nomad/blob/master/op.png)

operator mode allows operator, owner, and dev levels of network interaction on the local box connected to the local cluster.

### windows
0. [emacs](https://www.gnu.org/software/emacs/): an all-in-one text-editor and much much more.
1. [nomad](https://github.com/xorgnak/nomad): an interactive client for the nomad instance. 
2. [bash](https://www.gnu.org/software/bash/): the bourne again shell.
3. [barnard](https://github.com/layeh/barnard): mumble client which connects to the instance cluster mumble server.
8. [bluetoothctl](https://openbase.com/js/bluetoothctl/documentation): pair and connect to bluetooth devices such as headsets and keyboards.
9. [monitor](https://redis.io/commands/monitor): watch output for pub/sub and database interactions.