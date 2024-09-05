## Server Setup
### Installing ESXi and Setting up Networking
* First use Rufus to put the ESXi 8 iso onto a usb and plug it into your supermicro
* Browse to your assigned IP for your supermicro then sign in with creds emailed to you
![Screenshot 2024-09-04 194808](https://github.com/user-attachments/assets/5851071c-0c02-4c9e-baf0-c3d2827627a4)
* Head over to the `Remote Control` option across the top and select `iKVM/HTML5` which will pop up your remote console. Select `Power Control` and do `Set Power Reset`

![Screenshot 2024-09-04 195030](https://github.com/user-attachments/assets/5d85c676-e364-48ee-b170-06298a5a1f69)

* Once you see this screen start smashing F11 since that is the key to enter the boot menu. From there you will select the `USB` option which will enter the ESXi installer screen 
![image](https://github.com/user-attachments/assets/b77abe97-3fe5-43e0-b134-8aeff870866a)

* It will ask you to agree to some things but you end up at a menu of which it asks you which storage device you want to install ESXi to, select the smaller disk you supermicro has
* ESXi will take some time to install but once it is done, your device will reboot and once rebooted it prompts you to set the root password. Do so and write it down
* Plug an ethernet ethernet cable from the lab into one port on your server and an open port on the switch. From there select `Network Adapters` and activate the one that says `Connected` on the right side with space. Also deactivate the `Disconnected` currently active

![image](https://github.com/user-attachments/assets/43fefe72-278d-40ed-9e4a-9da775288bc2)

![image](https://github.com/user-attachments/assets/110dc87a-2b29-42f5-80ae-9be357e195bb)

* Set your IPv4 address configuration to your assigned address with the /24 subnet mask and the Freeman gateway of 192.168.3.250

![image](https://github.com/user-attachments/assets/28d0201a-0a2d-4425-8f6d-41a1a164b588)

* Also make sure to set your Primary and Alternate DNS servers to 192.168.4.4 and 192.168.4.5

![image](https://github.com/user-attachments/assets/cb6ba920-6c7b-44a7-ad5d-306bda9e0e25)

* Now you are able to browse to vSphere with the IP for your server and sign in with the root credentials you set
![image](https://github.com/user-attachments/assets/0f6c623e-6487-417c-b635-43c40703feb3)

### vSphere Setup
* My supermicro only has 1 SSD so I renamed it to `datastore1-super27`

![image](https://github.com/user-attachments/assets/80381af0-e5b3-48f4-9069-a9ee4a6e9644)

* I was able to upload the pfsense and xubuntu iso files to this ssd into the `ISOs` folder from the Cyber-Share network storage.

![image](https://github.com/user-attachments/assets/4d221875-2ec8-4199-86d6-8e66e2679796)

* Next is creating a Virtual Switch and a Port Group. Select `Add standard virtual switch` in the network menu. Remove the uplink option and name it `350-internal`

![image](https://github.com/user-attachments/assets/c70aaa7e-4cb8-42a6-b704-2d89e9ed669a)

* Do the same for a port group with `Add port group` with the following options making sure the Virtual switch is the one we just made

![image](https://github.com/user-attachments/assets/240ef4a1-1d24-434a-93bf-4cbd2cc00ace)

## Base VM + Xubuntu and pFsense Setup
### Base VMs
* For xubuntu: Create a VM using the xubuntu iso with 1 network adapter on 350-internal, do a minimal install, add a basic user. Poweroff, remove cdrom, snapshot named "Base". Specs: 5 gb ram, 2 cpu, 30 gb storage thin provisioned. 
* For pfsense: Create a VM using the pfsense iso with 2 network adapters, 1 on VM Network and 1 on 350-internal. Clear any addresses given and make sure no dhcp, poweroff, disconnect cdrom, snapshot named "Base". Specs: 2 gb ram, 1 cpu, 8 gb storage thin provisioned.
### Xubuntu Setup

### pfSense Setup

## Deliverables
* Deliverable 1 Screenshot showing successful login to your ESXi host with IP in screenshot

* Deliverable 2 Screenshot showing your two datastores, where the second one has a directory of two iso files

* Deliverable 3 Screenshot showing your virtual switch and associated port group

* Deliverable 4 Screenshot from your mgmt1 box showing your 10.0.17.0/24 address as well as your successful ping to an internet host
