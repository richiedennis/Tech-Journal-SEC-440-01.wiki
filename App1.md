## Build Guide
1. Run the `nmtui` command
2. Select the 'Edit a connection' option in the menu
3. Select the interface you want to configure
4. Enter the IP address **with the subnet mask**. Note: If the subnet mask isn't entered it will enter one by default.
5. Also enter a gateway and DNS servers as well as a search domain if applicable.
6. Go back to the main menu and click activate a connection and deactivate and reactive the interface.
7. At the menu again click on 'Set system hostname' and enter your hostname. 
8. Leave the `nmtui` menu and head back to the command line.
9. Enter the command: `sudo adduser _username_`(use whatever name you please). This will create a new user on the system.
10. Follow this up with: `sudo passwd _username_`. This will allow you to create a password for the new user.
11. Finally enter: `sudo usermod -aG wheel _username_`. This command gives the new user root access.
12. Reboot your system after for all changes to take effect. 

## Installing Webmin
1. We will start by adding the Webmin repository to the system. We can do this by creating the following file called `webmin.repo` in the /etc/yum.repos.d/ directory.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/webmin%20config%20file.PNG)
2. Then we will have to add the author's pgp key. This way our system can trust the repository. We can do this with the following commands:
* `wget http://www.webmin.com/jcameron-key.asc`
* `sudo rpm --import jcameron-key.asc`
3. Lastly, run the `sudo yum install webmin` command to install webmin.
4. You can confirm webmin is installed by typing `whereis webmin`. Your output should look similar to the screenshot below.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/whereis%20webmin.PNG)

## Assign DHCP Address

1. In order to assign a DHCP address, there are only a few simple things to do.

2. Run the command `nmtui` and click on edit a connection and then the interface being used for the internet. After that edit the DNS Address to the IP of where the DNS Server is as well as the search domain.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/nmtui.PNG)

3. Now after that connection is saved. Go back to the command line and run `sudo dhclient -r` to release the current IP.

4. Then run `sudo dhclient` to pick up a new IP.

5. Check the ip address and it should match an IP in the specified ip range you set on the DHCP Server. 