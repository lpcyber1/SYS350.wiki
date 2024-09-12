# Setup
## Add Server 19 and VCSA ISOs to DataStore 2 and make base for Windows Server 2019
* On your workstation, browse to the Cyber-Share drive then navigate to X:\ISOs\F24\SYS-350 and find the vCenter and Windows Server ISOs to download (`VMware-VCSA` and `SERVER_EVAL`)

![image](https://github.com/user-attachments/assets/5d3d5c73-1ba3-4c8a-af21-a8c2c3d687f7)

* Just like before, upload those to your vSphere's datastore with the datastore browser using the `upload` option

![image](https://github.com/user-attachments/assets/16fed19e-ac51-47cc-877b-d6660e05312e)

* Once the Windows Server ISO upload is done, create a new VM called `DC1-yourname` on `VM Network` for now. Give it 2 CPUs and 6-8 gb of ram (I went with 8 to be safe), leave the storage the default but make sure it is thin provisioned

![image](https://github.com/user-attachments/assets/b1bb2535-3884-441a-9c0d-bb656d8ec629)

## DC1-350

* Power on DC1 and once you get to the screen asking you for an administrator password, press the keys `ctrl` + `shift` + `F3` to enter audit mode. Once the VM has restarted move the sysprep window to the side, open up powershell and run `sconfig` to get to this menu

![image](https://github.com/user-attachments/assets/340fe1cd-1661-47f8-89d3-ad0943961bad)

* First, head to updates using the 6th option. Now you can do recommended or all updates, I press `A` for all to be safe and wait for those to install and for DC1 to restart

![image](https://github.com/user-attachments/assets/acc0df71-5c32-409d-96f4-7424270eb572)

* Set updates to manual, set the time zone to Eastern Standard Time, set hostname to `DC1-yourname`. Next step is to install VMWare tools (It bugged out on me everytime). So we'll install SSH now using the `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0` command. Bring the sysprep tab up and run it so your VM shuts off when it is done. After fully powering it off set its network to `350-internal` and change CDROM to Host Device. Take snapshot named `Base`

* Power the VM back on and set the Administrator password. Set the static settings for IPv4 (Your initial DNS will be 10.0.17.2 but moves on to 10.0.17.4 once you set your domain up)

![image](https://github.com/user-attachments/assets/a29073c9-72b9-4b5a-91e6-ec6f818ce3f7)

* Head over to Server Manager and select `Manage` then `Add Roles and Features`

![image](https://github.com/user-attachments/assets/3776985e-d1b4-4dd4-bd2a-ca796640efac)

* Select `Role-based or feature-based installation` and select DC1 to install ADDS/DNS with management tools (A prompt for installing the management tools will come up)

![image](https://github.com/user-attachments/assets/0a896303-da9b-4722-bd11-ea3c313d1e86)

* 


## vCenter Installation

# Deliverables
Deliverable 1.  SSH session from mgmt1 to yourname-adm@yourdomain@10.0.17.4.  With your session show the logged in user, their primary ad groups, and the A records for your primary zone similar to the screenshot below

![image](https://github.com/user-attachments/assets/42c08596-5149-4e87-8919-4f3cc2127106)

Deliverable 2.  Provide Screenshots that show:

Your current vCenter version (your’s should show an 8.X version)

![image](https://github.com/user-attachments/assets/0c875e7f-b3db-496b-8359-3830f34f4d2a)

Valid vCenter license

![image](https://github.com/user-attachments/assets/169cc9f5-efd5-4869-959d-3b2b152f4913)

Valid vsphere license

![image](https://github.com/user-attachments/assets/4e476b60-dac6-44e8-88b1-5dfadcb7a568)

Deliverable 3.  Provide a screenshot showing your named domain administrator login in the upper right of the vCenter UI.

![image](https://github.com/user-attachments/assets/b22622e8-dd18-49ea-8cc8-032d69bc6e03)
