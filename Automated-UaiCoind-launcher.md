## Purpose: 

Install dependencies for the UaiCoin, download the latest release of the linux build and run the UaiCoind at system startup using a AWS EC2 instance to get your nodes up and running automagically.
This method will work on (most) CryptoNote coins, if you edit slightly the script to download the correct files and use the proper launch arguments (depending on the coin).

## Follow these steps:

### Step 1
Launch a new instance and choose Ubuntu Server 16.04 LTS
![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.11.22.png)

### Step 2
Choose your prefered instance type
![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.11.31.png)

### Step 3
Under the `Configure Instance` tab, scroll and expand the `Advanced Details` box.

User Data: `as text`

Script:
```
#!/usr/bin/env bash
# use this installer to download and run uaicoind at system startup
# supports Ubuntu 16 LTS

sudo apt-get update
yes "" | sudo apt-get install build-essential python-dev gcc-4.9 g++-4.9 git cmake libboost1.58-all-dev librocksdb-dev
export CXXFLAGS="-std=gnu++11"
wget https://github.com/uaicoin/uaicoin/releases/download/v0.4.2.3/UaiCoin-v0.4.2.3-Linux.tar.gz
tar -xf UaiCoin-v0.4.2.3-Linux.tar.gz
./UaiCoind --enable-cors="*" --enable_blockexplorer --rpc-bind-ip=0.0.0.0 --rpc-bind-port=21898 --no-console
```
### WARNING: This script is maybe outdated by the time you read this, see the (maybe) updated version at: https://github.com/uaicoin/uaicoin/blob/master/startup.sh

(TODO: Get automatically the latest version because now you need to type in the exact version number, in the future it shall pull the latest Linux release.)
![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.13.51.png)

### Step 4
Open the following ports:

```
22
21897
21898
```
![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.15.04.png)

### Step 5
Review the instance launch configuration. Your ports shall be listed and in the user data you will see weirdo encoded string, this is normal
![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.15.29.png)

### Step 6
WAIT for at least 15 minutes in case of an ec2.micro. That may be more or less depending on your instance type and the size of the blockchain. 

Once you see that the instance has been booted up and that the post boot checks have completed - wait - then you can access the API just to check everything is fine by going to: 

`http://instance-ip:21898/getinfo`
![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.18.21.png)

### Bonus Step
Doesn't work as expected? Make sure you have waited enough time for the instance to install the dependencies and to sync the blockchain. It may take a lot of time.

If it still doesn't work, uh, ask Google =) 

## Additional resources:

https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-install-startup-linux.html (check the variants based on OS)

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html (I guess mostly for Amazon Linux)

https://pt.wikibooks.org/wiki/Guia_do_Linux/Iniciante%2BIntermedi%C3%A1rio/Compactadores/tar (Just in case...)

https://github.com/turtlecoin/turtlecoin/blob/master/easy_installer.sh (Original script that I have edited to make this one)