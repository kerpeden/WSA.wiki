# UBUNTU SERVER 21.10

* Update your OS packages:

`sudo apt-get update`

`sudo apt-get upgrade -y`

* Prevent cloudconfig from preserving the original hostname and reset the hostname:

`sudo sed -i 's/preserve_hostname: false/preserve_hostname: true/g' /etc/cloud/cloud.cfg`

`sudo truncate -s0 /etc/hostname`

`sudo hostnamectl set-hostname localhost`

* Remove the current network configuration:

`sudo rm /etc/netplan/50-cloud-init.yaml`

* Clean shell history and shutdown the VM:

`cat /dev/null > ~/.bash_history && history -c`

`sudo shutdown now`

* Reset the Machine ID:

`sudo rm /etc/machine-id`

`sudo systemd-machine-id-setup`