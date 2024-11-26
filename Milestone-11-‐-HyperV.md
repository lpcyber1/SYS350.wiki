## Installing Server 2019
* Copied the Win Srv 2019 ISO file from Cyber-Share over to my Freeman NUC and then used Rufus to make the usb bootable media. Installed Windows Server 2019 Datacenter (Desktop Experience)
* Once the install was done I set my IP 

![image](https://github.com/user-attachments/assets/b543ad9d-dc12-459b-906e-012a0d248704)

* I then partitioned the other disk my server has 

![image](https://github.com/user-attachments/assets/52839d6b-60b2-47a2-bd8c-869cfeac0f54)

![image](https://github.com/user-attachments/assets/f204428e-a9d6-4d93-b373-9dcea89a8c0f)

* Opened up Server Manager to install HyperV

![image](https://github.com/user-attachments/assets/8e69e905-ed55-4ede-9cea-7c9b5dbd813d)

![image](https://github.com/user-attachments/assets/a022ac53-05df-4076-b9a5-5c4550c11532)

* Created the virtual switches for WAN and LAN

![image](https://github.com/user-attachments/assets/24a734cb-71dd-472b-ae5d-01d31ff76b66)

## Installing Windows Admin Center - ‘WAC’
* Downloaded the msi from Microsoft

![image](https://github.com/user-attachments/assets/7b5fcd4f-f22e-4d82-a19f-a4999b81c025)

* Ran the msi and set the port as 6516

![image](https://github.com/user-attachments/assets/9a6c753d-51e0-4594-84a4-ef9c0f9e7afc)

* Installed the `Virtual machines and switches` extension in WAC

![image](https://github.com/user-attachments/assets/8b292f3d-f02b-4602-8ae0-2112d7181464)

## HyperV VMs
* Downloaded pfSense and Windows 11 ISOs from class 

![image](https://github.com/user-attachments/assets/9121e0e5-30ea-49f9-8c1f-448eb6bae2b2)

* Created a pfsense VM with the following options

![image](https://github.com/user-attachments/assets/30858793-3502-42cd-9db7-37065903cbd5)

* Added a second network adapter

![image](https://github.com/user-attachments/assets/1040681f-8a45-4589-afa1-55a1163c7fc0)

* Moved on to creating a Windows 11 VM 

![image](https://github.com/user-attachments/assets/34d478c8-03ca-4429-b6b7-e33098985e13)

* Powered on pfsense VM, went through pfsense install, powered off when asked to reboot or enter shell. Took snapshot then powered back on to be configured

![image](https://github.com/user-attachments/assets/0eaf6e29-bf82-4efb-8f34-fa11495e7eaa)

* Disclaimer, I set my IP adddresses mismatched. So the "WAN" on my pfsense VM is getting my "host" IP 192.168.3.227

![image](https://github.com/user-attachments/assets/cb1c56e9-6cd3-48d6-b4a0-fa02a4d3ba18)

![image](https://github.com/user-attachments/assets/48744199-de0d-4a1e-9a8c-bf3b1de5711b)

* Moved on to configure my Windows VM and finish the pfsense install

![image](https://github.com/user-attachments/assets/b16af96c-f922-486b-8b44-01c50fe58d4f)

* To bypass signing into a microsoft account in the initial setup, I put my VM into audit mode with `ctrl + alt + f3` and set a static IP initially to finish the pfsense install 

![image](https://github.com/user-attachments/assets/29724917-90c0-4e2f-b24c-f192a7ea368b)

* Created dhcp pool and set domain suffix to search 

![image](https://github.com/user-attachments/assets/1c7a86a2-54d1-4fa6-b60c-84dab01fb1d4)

## Deliverables

### Deliverable 1.  Provide a screenshot similar to the one below.

![image](https://github.com/user-attachments/assets/3652b52e-a648-4676-aa42-dbe110122100)

### Deliverable 2.  Provide a screenshot similar to the one below that illustrates that you have installed WAC and the extensions.

![image](https://github.com/user-attachments/assets/bf22ffcb-8fc5-4bf3-8113-fdcef9d8618c)

### Deliverable 3.  Provide a screenshot similar to the one below that shows connectivity from INTERNAL->WAN->GOOGLE Similar to the one below.

![image](https://github.com/user-attachments/assets/73170b77-cc5a-4d4c-adf2-03f0d086c1d1)

### Deliverable 4.  Tech Journal.  Discuss how you
* How you imported and configured your Windows 11 host.
* Installed HyperV and Management Tools (Powershell is great for this)
* Installed WAC
* Configured Your HyperV Networks (this is not straight forward)
* How you created and configured your firewall of choice


