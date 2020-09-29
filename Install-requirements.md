## Step 1 | Install Sigar on all linux servers using

```bash
wget https://netcologne.dl.sourceforge.net/project/sigar/sigar/1.6/hyperic-sigar-1.6.4.tar.gz
tar xvf hyperic-sigar-1.6.4.tar.gz
cd hyperic-sigar-1.6.4

sudo cp sigar-bin/lib/libsigar-`dpkg --print-architecture`-`uname -s | tr '[:upper:]' '[:lower:]'`.so /usr/lib
```
***
## Step 2 | Install Redis on one of your servers

### Step 2.1 | Docker-Compose

First the 'docker-compose.yml' must be downloaded. This is done as follows:
```bash
mkdir /opt/redis
cd /opt/redis
wget https://cdn.mediahosting.io/cloudservices/docker-compose.yml
```
then you must change the password in the `docker-compose.yml`file then you can **pull** and **start** die container with:
```bash
docker-compose pull
docker-compose up -d
```

### Step 2.2 | Linux Repo

```bash
sudo apt install redis-server
```
go to /etc/redis/redis.conf with nano, vi or sFTP and change the bind value

```bash
Before: bind 127.0.0.1
After: bind 0.0.0.0
```
and run `sudo service redis-server restart` to restart the redis-server.
***
## Step 3 | Install Insync for TemplateSync (Only needed for multi-root)
[Insync](https://www.insynchq.com/)
***
## Step 4 | Install Java 8

Debian 9 / 10
```bash
sudo apt install redis-server
```

Ubuntu 19.04 / 20.04
```bash
sudo apt update
sudo apt install apt-transport-https ca-certificates wget dirmngr gnupg software-properties-common

wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public | sudo apt-key add -

sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/

sudo apt update
sudo apt install adoptopenjdk-8-hotspot

java -version
```

to set the default version
```bash
sudo update-alternatives --config java
```
***
## Step 5 | Install requiert utils
```bash
sudo apt install zip unzip screen
```
