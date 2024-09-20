## Add DNS records for new ESXis

* Open up DNS Manager on DC1 and add the A records for nested 1, 2, and 3

![image](https://github.com/user-attachments/assets/8136467d-5786-4d99-affc-94efb8ed829b)

## Changing ESXi VM Startup

* Browse to your vSphere environment and open your Virtual Machine folder. Right-click on your VMs and select `Autostart` which will show options for `Start Earlier` or `Start Later`. Use these options to get your VM autostart options like this

![image](https://github.com/user-attachments/assets/1ba387b5-9239-44af-b95e-2ba675fab82d)

## Making ESXi Templates

* Shoutout Natalie for sharing the OVA template with me in Google Drive since the web server was down. I downloaded it from there to my mgmt VM

![image](https://github.com/user-attachments/assets/a8cb97ee-cb2e-4664-96d9-6599ef62c952)

* Browse to your vCenter server, I created a folder for my nested VMs to be located. But right-click and select `Deploy OVF Template...`

![image](https://github.com/user-attachments/assets/928eab25-0a93-4f49-9bb6-e00b980415c0)

* Select `Local file` and find the OVA file in your downloads then click next

![image](https://github.com/user-attachments/assets/cd0a1fca-e300-486c-8bed-8e61a132cc26)

* Rename the VM and select where it will be located

![image](https://github.com/user-attachments/assets/41fb38a4-9a1f-48d1-8245-5e1c5d60cbc1)

* Select the datastore you are storing the VMs on and make sure you have selected the `Thin Provision` option

![image](https://github.com/user-attachments/assets/500fb9a7-b8df-41ef-9f43-ce1576f43568)

* Put it on 350-internal

![image](https://github.com/user-attachments/assets/ea1bf8b2-3ca6-490f-98fe-2b05275e4128)

* Go through and enter the proper configs to each field then select `Finish`

![image](https://github.com/user-attachments/assets/83a2c149-c0f5-4df5-84ca-7842c790409d)

* Repeat this for Nested 2 and 3

![image](https://github.com/user-attachments/assets/c26619d5-e3e6-4ba0-97b6-b399b524a6fe)

## Add DHCP to the Network

* I am adding a DHCP server to my DC1 VM. Open up Server Manager and click `Add Roles and Features`. Then click next and next then select `DHCP Server` as shown below. Make sure to include management tools

![image](https://github.com/user-attachments/assets/004e55b2-f6cc-4b18-91db-cb418c593993)

* You will get an alert for post installment configuration, click on this. It will ask you about what user to use for authentication so we will use our domain admin account

![image](https://github.com/user-attachments/assets/a1571303-a575-4d65-9089-aa6d377b2596)

* Open up DHCP Manager from Server Manager

![image](https://github.com/user-attachments/assets/2568399b-103e-4ac2-967d-9474522ebf69)

* Right-click `IPv4` and select `New Scope`

![image](https://github.com/user-attachments/assets/1e264a47-97dc-422e-85c5-0cc60d4ff558)

![image](https://github.com/user-attachments/assets/75f63846-faa2-48b4-a15a-1a997a4b520f)

![image](https://github.com/user-attachments/assets/10041fa4-d178-411d-9064-0d1690ff9166)

![image](https://github.com/user-attachments/assets/70e391df-8aae-432c-ad1b-870761498288)

![image](https://github.com/user-attachments/assets/fcf78f4d-afec-4182-af5b-b56b4bc1ac55)

## Create a new VM for templating

* Created a new Xubuntu VM to be converted to a template

![image](https://github.com/user-attachments/assets/22b9ceba-1c7a-4109-85d6-08352cd512c0)

* Added a deployer user, moved on to makeing sure perl was installed and running `sudo apt upgrade -y`. Powered off, removed CD-ROM, took snapshot named base. 

* Converted it to a template in vCenter interface by right-clicking on the VM and moving my cursor to the `Clone` and clicking `Clone to Template`

![image](https://github.com/user-attachments/assets/6d0a6a40-8ddf-4b00-9954-965afd4395c6)

![image](https://github.com/user-attachments/assets/52c0426f-779c-401f-b574-b84f8f53f5d8)

## Create New VM from Template

* Added the VM Customization Specification 

![image](https://github.com/user-attachments/assets/59b1d5c7-9f2a-48bb-a1a5-3559e4758e2d)

![image](https://github.com/user-attachments/assets/38430a41-8e02-415b-b283-edf6b2e44484)

* Created the new VM by right-clicking on the template, and selecting `New VM from this Template`

![image](https://github.com/user-attachments/assets/1e0db2e9-6011-4389-8330-8772df1b7867)

* Named it xubuntu-template-test, put it datastore1, selected the option `Customize the operating system`

![image](https://github.com/user-attachments/assets/e9aa947d-1f20-499d-b56b-d9527df9a7e2)

* Selected `Xubuntu-Specifications` that I had just created

![image](https://github.com/user-attachments/assets/fd369cc0-cce7-4f9a-a1c1-24d4c6c785bb)

* Continued and selected `Finish` at the end and waited for it to be cloned

![image](https://github.com/user-attachments/assets/a581eb70-a630-4716-bf03-346392df18ef)

## Creating a template for Rocky

* Creating base VM

![image](https://github.com/user-attachments/assets/8c45c658-be67-4991-99f8-d2c05747d6e9)

* Creating deployer acct, running `sudo yum upgrade -y`

![image](https://github.com/user-attachments/assets/e666df01-0b67-4505-817a-1615ec306d79)

* Installed [VM-Tools](https://docs.rockylinux.org/guides/virtualization/vmware_tools/) and perl. Shutdown, remove cdrom, took snapshot for Base. Cloned to template

![image](https://github.com/user-attachments/assets/54d9e744-ce2f-4ce1-8451-70a4497bdf75)

* Created `Rocky8-Specification`

![image](https://github.com/user-attachments/assets/ae4416cd-e360-41e8-bf86-57365e3f521e)

![image](https://github.com/user-attachments/assets/4fd384bc-06e0-4f4d-b6f3-469f59c292a2)

![image](https://github.com/user-attachments/assets/58849953-fe8f-4874-85ea-d22c0fececdb)

* Created a new VM from the template using the specification

![image](https://github.com/user-attachments/assets/5004d487-490e-4ffc-9d65-4cc08faa0990)

![image](https://github.com/user-attachments/assets/a963760e-72e9-4b47-902e-706b1495bd12)

## Deliverables

* Deliverable 1.  Provide a screenshot showing the A records for nested 1-3 similar to the one below.

![image](https://github.com/user-attachments/assets/33cf005c-b77d-4e18-9aa8-3d05df3a3bec)

* Deliverable 2.  Provide a screenshot that shows your 4 hypervisors (the nested ones are virtual)

![image](https://github.com/user-attachments/assets/5a12deaa-412b-4568-aae1-bf9414034f30)

* Deliverable 3.  Find the Cloning Task in the vCenter Task Console and provide a screenshot of the successful deployment similar to the one below.

![image](https://github.com/user-attachments/assets/3b5bc9c9-cf5d-453e-bfda-abd2933783c6)

* Deliverable 4.  Create another VM and Custom specification for Rocky 8.  
Deploy the template with a custom IP address.  Provide a screenshot of both the cloning task as seen in Deliverable 3.  As well as a screenshot of the VMs powered on IP address that should match the one entered during New VM Creation.

![image](https://github.com/user-attachments/assets/c3db836e-579d-4c92-9c06-2fefc2d8bad6)

![image](https://github.com/user-attachments/assets/30ca63dd-7e2e-4f28-93a0-3460fefbcd41)


