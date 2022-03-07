## Build Guide
1. Run the `nmtui` command
2. Select the 'Edit a connection' option in the menu
3. Select the interface to configure
4. Enter the IP address **with the subnet mask**. Note: If the subnet mask isn't entered it will enter one by default.
5. Also enter a gateway and DNS servers as well as a search domain if applicable.
6. Go back to the main menu and click activate a connection and deactivate and reactive the interface.
7. At the menu again click on 'Set system hostname' and enter the hostname. 
8. Leave the `nmtui` menu and head back to the command line.
9. Enter the command: `sudo adduser _username_`. This will create a new user on the system.
10. Follow this up with: `sudo passwd _username_`. This will allow the creation of a password for the new user.
11. Finally enter: `sudo usermod -aG wheel _username_`. This command gives the new user root access.
12. Reboot the system after for all changes to take effect. 

## Installing Webmin
1. Start by adding the Webmin repository to the system. This can be done by creating the following file called `webmin.repo` in the /etc/yum.repos.d/ directory.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/webmin%20config%20file.PNG)
2. Then add the author's pgp key. This way the system can trust the repository. This can be done with the following commands:
* `wget http://www.webmin.com/jcameron-key.asc`
* `sudo rpm --import jcameron-key.asc`
3. Lastly, run the `sudo yum install webmin` command to install webmin.
4. Confirm webmin is installed by typing `whereis webmin`. Output should look similar to the screenshot below.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/whereis%20webmin.PNG)

## Deploying KDE
1. In order to configure Webmin, browsing to it on a Web Browser must be a capability. To do this, deploy a desktop environment known as KDE. The first step is enabling and updating repositories. This can be done by running the following commands:
* `sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm`
* `sudo dnf update -y`
* `sudo dnf --enablerepo=epel,powertools group -y install "KDE Plasma Workspaces" "base-x"`
2. After the installation set the GUI to run default when the system is turned on. Also enable SDDM window manager and disable GDM window manager.
* `sudo systemctl set-default graphical.target`
* `sudo systemctl disable gdm`
* `sudo systemctl enable sddm`
3. After doing all of that `reboot` the system and see the KDE GUI.

## Create A User
1. After browsing to Webmin on the desktop environment and logging into the root account when prompted, there should be greeted with a Webmin Desktop that appears similar to the screenshot below.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/Webmin%20Desktop.PNG)

2. In order to create a privileged user, click on Webmin on the menu on the left and then select Webmin Users within the ensuing drop-down menu.

3. When the page loads, click on "create a new privileged user." To create a regular user without any privileges, click on "create a new safe user."

4. Within the 'Webmin user access rights' menu (shown below), fill out the username, password, and Real Name for the new user. Also browse the following three menus below (User interface options, Security and limit options, Available Webmin modules) to change languages, minimum password length, and inactivity logout time and add modules like Webmin Actions Log, servers, and services. Only the first menu is required to create a user, however.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/create%20a%20webmin%20user.PNG)

5. Click create a user and the new user should be created! Log out of Webmin and log back in as the new user.

## Configuring DNS
1. First, ensure that the DNS module is installed in Webmin.
2. Within the menus on the left, click on Unused Modules to show a drop-down menu. Scroll down to 'BIND DNS Server'. Click on this and then click the green Install button. (If there is no 'BIND DNS Server' within this drop-down menu, the module is likely already installed and can be found under the Servers menu instead).
3. After the module is installed there should be a handful of boxes within the BIND DNS Server menu. To create a new Domain, scroll down to where it says **There are no DNS zones defined for this name server** and click 'Create master zone.'

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/webmin%20dns%20menu.PNG)
4. Fill out the ensuing menu with a domain name and an email and a template IP address and the rest of the menu can be left as the default. Make sure the forward zone option is selected at the top of the page. There should now be a master zone.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/richard.PNG)

5. Before adding any addresses, ensure there is a reverse address as well. Go back in and add a master zone but this time with the reverse zone option selected. Make the name of this zone the first three octets of the IP addresses are within the domain. An example would be `192.168.1`.
6. Now attempt to create Address Records. Go into the forward zone and Click on Address. Type in a name and address. There should now be an Address at the bottom of the Address Records. Make sure under Update reverse, the Yes box is marked. This will automatically add the addresses into the reverse zone that was configured so it won't have to do it manually. See following screenshot.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/new%20address%20records.PNG)

7. After all the addresses are in and saved. Head back into the main Bind DNS Server page and click the Check BIND config button. This will display if there any errors that will have to be resolved for the the DNS Server to work. If there are some, address them. 

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/checkbindconfig2.png)

8. If there are no errors, power on the server. Click on the power on button in the top right corner of the server page, if the button looks like the following screenshot after being clicked, it means the server is up and running!

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/restartdns.png)

## Configuring DHCP
1. First, ensure that the DHCP module is installed in Webmin.
2. Within the menus on the left, click on Unused Modules to show a drop-down menu. Scroll down to 'DHCP Server'. Click on this and then click the green Install button. (If there is no 'DHCP Server' within this drop-down menu, the module is likely already installed and can be found under the Servers menu instead).
3. After 'DHCP Server' is installed, go to the page for it and click Add a new subnet towards the top of the page. 
4. Fill in the required fills like below including Network name, address, netmask, and address range.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/create%20subnet.PNG)

5. After seeing the subnet pictured on the menu, click on the option below it, 'Edit Client Options.'
6. Enter the domain (college.com) as well as a DNS address of where the DNS Server is (192.168.1.100)
7. Save this and then scroll to the bottom of the DHCP menu. Click on the green Start Server button and the server should be active!

## Configuring Samba File Services
1. The Samba module should be found under the Un-used Modules section in the menu on the left. If it isn't installed, that will have to be done before server creation can take place.
2. After the installation some default shares should be created allowing for all users within the file share to be able to read and write to the home directory.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/samba2.png)

3. To create a new share, click the Create a new file share button. Within this menu, fill out a Share name and choose the directory to share. Leave the rest of the menu as default.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/samba4.png)

4. After this, at the main Samba page, click on the newly create share. Click on the Security and Access Control menu. Here, add the valid users that should be able to use this file service. 

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/samba%20security%202.png)

5. Now go back to the share and click on File Permissions. Change the Force Unix file mode and Force Unix Directory Mode to 755.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/samba%20file%20permissions%202.png)

6. Finally, go into the Webmin Users module and ensure that all Unix Users are synced with Webmin.

7. After this is complete, files created in the /home directory by a valid user should be able to be accessed by other users on any client within the Domain. 

## Configuring Apache Webserver
1. The Apache Webserver module should be found under the Un-used Modules section in the menu on the left. If it isn't installed, that will have to be done before server creation can take place.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/apache1.PNG)

2. On the Apache Webserver page start by clicking 'Create virtual host' and setting up an apache page.
3. On the creation page make sure to enter a Specific Address (the address the webserver is running on) and the Port (typically port 80).

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/apachenew2.png)

4. Using a web browser and searching for the IP and Port Number should yield a similar result as the screenshot below.

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/apachebrowse.PNG)