## Build Guide:
Step 1- Make sure machine is cabled properly. <br/>
Step 2- Setup machine with windows setup guide <br/>
Step 3- Go here <br/>
![image](https://user-images.githubusercontent.com/71113185/143953621-ee03764a-0018-4260-ae07-a406df10ef54.png) <br/>
and then follow these steps <br/>
![asdf drawio (1)](https://user-images.githubusercontent.com/71113185/143958115-62a2a47c-c97e-4c20-82a1-ad7e152c831e.png) <br/>

## DHCP
1. Edit the ipv4 settings to optain an IP and DNS automatically
2. Open a command line and type the following two commands to get a DHCP address:
`ipconfig /release`
`ipconfig /renew`

## Samba File Services
1. Open File Explorer and right click on 'This PC' and select 'Add a network location'

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/samba%20add%20location.png)

2. Once in the menu, select 'Choose a custom network location.' Here enter the file share in the following format: \\\ {IP of system hosting samba}\\{name of file share}. Example: \\\192.168.100.2\Home Custom Share

![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/Samba%20Windows.PNG)

3. After, the wizard will require credentials of an authenticated Samba user to allow the file share to be created. Using the Root credentials from the synced Samba users should work.

 ![](https://github.com/richiedennis/Tech-Journal-SEC-440-01/blob/main/samba%20works.PNG)