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
1. Start by adding the Webmin repository to the system. This can be done by creating the following file called `webmin.repo` in the /etc/yum.repos.d/ directory.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/webmin%20config%20file.PNG)
2. Then add the author's pgp key. This way our system can trust the repository. This can be done with the following commands:
* `wget http://www.webmin.com/jcameron-key.asc`
* `sudo rpm --import jcameron-key.asc`
3. Lastly, run the `sudo yum install webmin` command to install webmin.
4. You can confirm webmin is installed by typing `whereis webmin`. Your output should look similar to the screenshot below.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/whereis%20webmin.PNG)

## Accessing Samba File Share
1. Default CentOS cannot mount Samba shares so the cifs-utils package must be installed with the following command: `yum install cifs-utils`
2. Next, create a group that will contain users that need access to the share. This can be done with the following command: `groupadd -g 6000 _nameofgroup_`
3. Then add the users to the new group: `usermod -G _nameofgroup_ -a _user_`
4. Create a directory to mount the Samba share to: `mkdir /samba_share`
5. Finally, mount the share with the following command: `sudo mount.cifs \\\\[ip of samba server]\\[name of share] samba_share`. 
* Example: `sudo mount.cifs \\\\192.168.100.2\\WebminShare samba_share`
6. There will be a prompt for root credentials for the share. Enter that in and the share should be available!