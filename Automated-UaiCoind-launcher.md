## Purpose: 

Install dependencies for the UaiCoin, download the latest release of the linux build and run the UaiCoind at system startup using a AWS EC2 instance to get your nodes up and running automagically.
This method will work on (most) CryptoNote coins, if you edit slightly the script to download the correct files and use the proper launch arguments (depending on the coin).

## Steps:

Launch a new instance and choose Ubuntu Server 16.04 LTS
![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.11.22.png)

Choose your prefered instance type
![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.11.31.png)

Under the `Configure Instance` tab, scroll and expand the `Advances Details` box.

![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.13.51.png)

![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.15.04.png)

![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.15.29.png)

![](https://raw.githubusercontent.com/uaicoin/branding/master/startup-ec2/Screen%20Shot%202018-04-10%20at%2023.18.21.png)

## Additional resources:

https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-install-startup-linux.html

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html

https://pt.wikibooks.org/wiki/Guia_do_Linux/Iniciante%2BIntermedi%C3%A1rio/Compactadores/tar

https://github.com/turtlecoin/turtlecoin/blob/master/easy_installer.sh