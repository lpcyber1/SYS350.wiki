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

* After the install finishes, you will get a notification in Server Manager about post installation configuration to promote your DC to a domain controller. Select it and it will bring up the menu for creating your domain. 

![image](https://github.com/user-attachments/assets/11d1c1c9-96c7-4c82-a607-a521c5a75019)

**Not my [pictures](https://medium.com/@yasithkumara/how-to-create-a-domain-and-a-domain-controller-in-a-windows-server-2019-virtual-machine-e70587e2fbe2) for these few parts as I'm documenting this after the fact**

![image](https://github.com/user-attachments/assets/5cd595b8-cdac-45fb-9bb8-50614b5c3f28)

* Set the DSRM password and continue with the defaults 

![image](https://github.com/user-attachments/assets/cffa8eba-5b7f-486e-b9e6-11ac61f62c1b)

![image](https://github.com/user-attachments/assets/31970ea2-dd5a-4a4b-a02b-557aa12e0fb9)

![image](https://github.com/user-attachments/assets/829a6e35-d0d4-47cf-bf17-896a5c98a9eb)

* Create your domain admin account named `yourname-adm` and add it to the groups; `Domain Admins` and `Enterprise Admins`. 

![image](https://github.com/user-attachments/assets/684ff038-bb6a-4d4c-9893-231830adfae7)

* Then move on to making A and PTR records for the following

![image](https://github.com/user-attachments/assets/341dc4eb-b032-42f4-9e01-25c0bda645d5)

## vCenter Installation

* Head over to MGMT1 and set your DNS server to 10.0.17.4 and search `yourname.local`

![image](https://github.com/user-attachments/assets/a83be26e-3aca-4f8c-b0f0-5a1eff57d0f7)

* Make sure your ESXi host is using the time server `pool.ntp.org`, then mount the VCSA and connect CDROM

![image](https://github.com/user-attachments/assets/d233a9f5-f85b-486b-b5f4-90e9e7a6691d)

* Open the console for your VM, and run the vCenter installer with `cd /media/yourname/VMware\ VCSA/vcsa-ui-installer/lin64/` and `./installer`

![image](https://github.com/user-attachments/assets/486cd7df-ab40-4b93-b96a-85eea951bb18)

![image](https://github.com/user-attachments/assets/ee4150ce-5320-4539-b863-1da1e985cb8d)

* This will bring up Stage 1 of the vCenter install

![image](https://github.com/user-attachments/assets/74519440-f23f-4f62-992a-15497dedf3be)

* Continue with the Stage 1 install as follows entering the ESXi IP and your ESXi root password

![image](https://github.com/user-attachments/assets/40862ee3-8c58-461d-894d-c9477c312937)

* Set the VM name for your vcenter server and set its root password

![image](https://github.com/user-attachments/assets/98fc248b-7519-42b6-a873-708ff1e96b21)

* Set `Deployment size` to `Small` and hit next

![image](https://github.com/user-attachments/assets/c6e527de-369e-4fc0-b71e-562edc71e1d9)

* Select your datastore and enable thin disk mode!

![image](https://github.com/user-attachments/assets/8dcba70a-dad8-4449-93bd-ecb36ef6b7a0)

* Configure your network settings

![image](https://github.com/user-attachments/assets/dda61896-1fb3-42f9-8790-5a69db7de85e)

* Hit next and complete to complete Stage 1 of the vCenter deployment 

![image](https://github.com/user-attachments/assets/9a7763d3-fef1-4609-8c4c-ad0e6b02e97d)

* For Stage 2, it will ask you to synchronize time with a server. (Again the following [images](https://masteringvmware.com/how-to-install-vcenter-server-8-step-by-step/) aren't mine as this is after the fact) We are using `pool.ntp.org`

![image](https://github.com/user-attachments/assets/e03a2880-fb9d-4d32-a230-73b472fa1767)

* Set your vsphere.local sso name and administrator password as we are not domain joining quite yet 

![image](https://github.com/user-attachments/assets/20391295-151f-4859-8363-bd233327c80a)

* Do not join CEIP and hit next. Then select finish, this will complete Stage 2 and finish the vcenter server install (it will take forever to complete)

![image](https://github.com/user-attachments/assets/2d8c4873-6c96-4640-8af0-5b4b71eb54db)

![image](https://github.com/user-attachments/assets/4bef1db3-0fd5-45ad-8a09-e048e96fba1e)

* Now we are able to browse to our vCenter server using the url its new VM tells you, but we made A records so browse to `vcenter.yourname.local` and sign in with your `administrator@vsphere.local` account **If you haven't already add a :5480 to your url to browse to the management console for vcenter** You need to make sure that your domain controller, ESXi host, and vCenter server are all using the same time server. 

![image](https://github.com/user-attachments/assets/cdd6121b-5857-4178-81ff-f2de8857713b)

* Go over to the regular vcenter console, right-click vcenter.yourname.local to bring up the options and select `New Datacenter` and name it `SYS350`

![image](https://github.com/user-attachments/assets/f501e06b-4467-45fb-82a7-42e3dd1a0a1d)

* Right click your new datacenter and select `Add Host` then enter the IP or hostname of your ESXi. It will prompt your for where to store your VMs and just put them under your hosts folder

![image](https://github.com/user-attachments/assets/f80c35b7-8749-472f-b571-c8220c047626)

* Finally, we are going to domain join our vcenter server. Head to `Administration` then `Single Sign On` to `Configuration`. Select the drop-down menu as shown to bring up `Active Directory Domain`

![image](https://github.com/user-attachments/assets/2fd6f23f-bf56-43b3-90d1-bf4c3ba1a8e2)

* Select `JOIN AD` then enter your domain admin creds 

![image](https://github.com/user-attachments/assets/9c84baa0-076b-40b7-ac7d-b78d9e7ed759)

* Once it is successfully domain joined, you will need to restart your vCenter server. I opened up the VM and restarted it from there by signing in with my root password after hitting `F12`

![Screenshot 2024-09-11 221421](https://github.com/user-attachments/assets/82e71900-6df6-4c7b-9c76-c58845825134)

* After signing in hit `F11` to restart. It takes awhile for the web appliance to come back up. 

![image](https://github.com/user-attachments/assets/7b8687e2-b2bc-4018-843e-b0696e419066)

* Once it is completely restarted, we can sign into vcenter with our admin account (Don't forget to add your domain admin account to the vsphere administrator group)

![image](https://github.com/user-attachments/assets/dfa87eac-fb42-4618-abdb-c0ebaa670e43)

![image](https://github.com/user-attachments/assets/e7f0d963-ac04-4743-b245-eac4b353ace0)

![image](https://github.com/user-attachments/assets/79fb64ae-0962-4fbd-8bd6-02ef6705205c)

* Milestone 2 should be complete after this

![image](https://github.com/user-attachments/assets/fcf30153-f288-4a67-b4b0-cb0d8f969895)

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
