## Install Cloud

## Step 1 | Install the requierments
[Click here](https://github.com/einfachBlu/CloudServices/wiki/Install-requirements)
***
## Step 2 | Download the Cloud

Create basic folders
```bash
mkdir /home/cloud
mkdir /home/sync
```

Install the Coordinator
```bash
mkdir /home/cloud/coordinator
cd /home/cloud/coordinator
wget https://cdn.mediahosting.io/cloudservice/jars/coordiantor.zip
unzip coordiantor.zip
chmod +x start.sh
```

Install the Starter
```bash
mkdir /home/cloud/starter
cd /home/cloud/starter
wget https://cdn.mediahosting.io/cloudservice/jars/starter.zip
unzip starter.zip
chmod +x start.sh
```
