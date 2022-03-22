## Build Guide:
1. Make sure the firewall is cabled properly. It needs to be on the same lan as the host machine. <br/>
2. Assign interfaces. Press 1 and go for it. Put in the mac addresses and assign wan as the em0 and the lan as the em1. Don't configure vlans. Just hit enter when it asks for optional interface. If it just stops working afterwards and doesn't allow the ability to select an option again, wait 2 minutes then send ctrl+alt+delete. It seems to restart the system. Make sure to confirm that the previous settings are still in place when rebooting. Note that it will take like 5 minutes to reboot. <br/>
3. Set IP addresses. Hit 2 and fill out the wan address first and then the lan address. DHCP, IPV6 or HTTP isn't necessary. 
4. Configure IP on the windows host machine. Ensure this is done while under the admin account. To do that just go to lusrmgr.msc and add a user. After the form is filled out it will reset to zero, just close the form prompt and the new account will appear. Then add the account to the administrator group. Do this by hostname\Administrators. <br/>
5. Open Pfsense on workstation by typing the ipaddress of the firewall. Set the hostname and the domain name. Set the primary dns to 8.8.8.8 <br/>
6. The only thing left to do more is configure the wan by unchecking "Block private networks from entering via WAN". After everthing is done and saved, the pfsense page should resemble the following screenshot.<br/>

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/pfsense.PNG)