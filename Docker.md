## Summary
Setup docker with Redmine. Redmine is a project management software that the gamer people like to use.

## Networking
* Set the hostname of the box
  * `sudo hostnamectl set-hostname [name]`
  * `sudo vi /etc/cloud/cloud.cfg`
  * Set `preserve hostname : true`
* Set up the networking options
  * `sudo vi /etc/netplan/50-cloud-init.yaml`
  * Hostname: Docker
  * IP: 10.0.5.50/24
  * DNS Servers: 10.0.5.5, 10.0.5.6
  * Search Domain: group3.local
## Installing Docker
* Install the apt-transport-https, ca-certificates, curl, and software-properties-common packages
  * `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
* Add the docker keys to apt
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
* Add the docker repository to apt
  * `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`
* Install docker
  * `sudo apt update`
  * `apt-cache policy docker-ce`
  * `sudo apt install docker-ce`
* Add the docker user to sudo?
  * `sudo usermod -aG docker`
  * `sudo ufw allow 32768/tcp`
  * `sudo apt install docker-compose`
  * `sudo docker-compose up`
  * `sudo dockerd`