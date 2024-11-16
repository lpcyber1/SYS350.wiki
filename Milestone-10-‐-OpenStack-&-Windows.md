## Documentation
### Prerequisite
* Enable IP Forwarding and uncomment the line `net.ipv4.ip_forward = 1` in `/etc/sysctl.conf`

![image](https://github.com/user-attachments/assets/16b7f3b3-7b50-4b03-b936-18b29b817ae9)

### Dependencies and KVM
* Ran `apt upgrade` then installed dependencies/KVM with apt 

![image](https://github.com/user-attachments/assets/0a1bef22-d161-49ce-9462-99828f2011ff)

* Checked if `libvirtd` is valid

![image](https://github.com/user-attachments/assets/6b2a0972-253c-4832-99fe-3ea5f0a9f731)

* Added my user to the `libvirt` group

![image](https://github.com/user-attachments/assets/740d1027-6cf9-4076-a6b6-9d4b775545c5)

### Image Creation
* Downloaded the VirtIO iso and Win Server 2019 iso from class website

![image](https://github.com/user-attachments/assets/24b73577-a751-4192-8372-6e6bb25341dd)

* Moved them to `/var/lib/libvirt/images`

![image](https://github.com/user-attachments/assets/198a7b17-2fbb-4baa-ada7-c421661a5268)

### Building the base image
* Clicked `file` then `New Virtual Machine`

![image](https://github.com/user-attachments/assets/8f3a9287-f6d7-441f-a51a-f8e09d7c191c)

* Selected `Local install media (ISO image or CDROM)`

![image](https://github.com/user-attachments/assets/38f43250-4b00-4154-9d38-c275ac5c9f6c)

* Selected the Win Server 2019 iso and update the os I am install to reflect it

![image](https://github.com/user-attachments/assets/1565ffa8-bdbf-4011-8a3e-014bf67402bb)

* Set Memory and CPU

![image](https://github.com/user-attachments/assets/3412b4a5-bdd6-4954-8a9d-5e70c3ff3dc4)

* Set storage

![image](https://github.com/user-attachments/assets/41f386e3-a378-4d99-94c1-fecf7760d2ce)

![image](https://github.com/user-attachments/assets/43775d4a-1b07-49b9-836d-46dda08a7008)

* Added another SATA CDROM for virtio-win

![image](https://github.com/user-attachments/assets/c738cd03-b678-4f59-b3cd-a864d43fb1b7)

![image](https://github.com/user-attachments/assets/ff539dc7-0f56-429c-90e4-ad3fdfc8f115)

* Installed Windows with the following options

![image](https://github.com/user-attachments/assets/b44dda0a-3a82-44c5-b03c-77e23c77ff70)

![image](https://github.com/user-attachments/assets/83f99008-85e2-4b81-8b10-ee101cb9e318)

![image](https://github.com/user-attachments/assets/a08a6305-35fb-4528-848f-79b74148b963)

* My install at the moment looks like it is in the clear. Set updates to manual, time zone to est, and updated OS

![image](https://github.com/user-attachments/assets/6f6cfff0-98c7-4ad5-a8be-cc9e3fd74094)

* Ran the Virtio Driver install setup

![image](https://github.com/user-attachments/assets/0fb42e0e-dbb3-4696-a2d9-0b77f1f78811)

* Ran QEMU guest agent setup too

![image](https://github.com/user-attachments/assets/48df8654-c73f-4957-abc9-dcbf58fe475c)

* Used `wget` to install chrome from class web server

![image](https://github.com/user-attachments/assets/7fbffb44-9387-4eb2-b645-f5af2b5693db)

* Downloaded the Cloudbase-Init Setup and ran it

![image](https://github.com/user-attachments/assets/e7612470-3f41-489c-8ac6-93a069e3cf5c)

* Ran Sysprep through it after waiting for updates to install

![image](https://github.com/user-attachments/assets/535d375d-cdcc-4412-9075-476e1015db09)

### Image Import into Openstack
* Created floating IP for instance

![image](https://github.com/user-attachments/assets/bb4474f7-22c1-48b1-afe4-893360b8bf36)

* Copied file over to my home directory and ran two commands to change ownership 

![image](https://github.com/user-attachments/assets/bd390f2e-7e6e-42f8-be94-58d04f90e7ec)

![image](https://github.com/user-attachments/assets/4323bcef-83c2-4f5e-975e-f850aec1c8d0)

![image](https://github.com/user-attachments/assets/4db98d78-5e66-4007-9928-a04702844f73)

* Created the image in openstack 

![image](https://github.com/user-attachments/assets/784e0d86-be82-442a-9ec2-44b9de5d8f5d)

### Launching a new instance from the image
*  Created new flavor

![image](https://github.com/user-attachments/assets/49351fe7-e001-4f35-a1bc-b25da41c4ab4)

* Launched new image

![image](https://github.com/user-attachments/assets/11a92294-922d-46e5-b085-8729edfb55be)

* Added to security group

![image](https://github.com/user-attachments/assets/2cfd2d86-93c2-4bac-bf7c-48e9efffe079)

* Set floating IP 

![image](https://github.com/user-attachments/assets/bbd0d8e3-39ff-421e-bd97-04fef986e13e)

* Accessed console

![image](https://github.com/user-attachments/assets/b1539764-d225-4b88-9ed0-595a476f16f8)

## Deliverables
### Deliverable 1.  Provide a screenshot showing your running KVM. Show it with some proof you are on your super.


![image](https://github.com/user-attachments/assets/0e6aa0e5-add8-4e69-91b8-7044d6a018df)

### Deliverable 2.  Provide a screenshot similar to the one below that shows:
* Instance page with sys350 Server 19 instance Active
* Instance created with your customized flavor and keypair
* Fixed and floating IP address allocated to the instance
* Terminal open to show you are on your Ubuntu with your name & super’s unique IP

![image](https://github.com/user-attachments/assets/1acb4c68-ce0a-47e9-9d21-8f0439722103)

### Deliverable 3.  Provide a screenshot similar to the one below that shows:
Show your instance and floating IP along with successful ping to the floating IP

![image](https://github.com/user-attachments/assets/d9c57f20-3ab6-4f9e-8d6b-7806eabc2210)

### Deliverable 4.  Provide a big happy screenshot similar to the one below that shows:
* All Instance details
* security groups, the two ip addresses
* A remmina session to your instance 
* Show the remmina connections ip address
* A ping from your Windows Server to your Ubuntu host (superX)
* A ping from your Windows Server to the internet
*A terminal window on your Ubuntu host (superX) showing:
* your Freeman IP address
* a ping to the floating IP of your Server19 instance and a partridge in a pear tree (doesn’t count towards grade)

![image](https://github.com/user-attachments/assets/56757c7e-4c1e-4d8c-90a3-adf005fc08df)

* **I am having a problem pinging and rdp into the instance but the instance still has internet connection. It is probably an error on my part with security groups or network settings.**

### Deliverable 5.  Tech Journal.  Thoroughly document, screenshot, and describe what you did within your environment to generate and import the image and spawn the windows instance.  Reflect on how this image preparation and deployment compared to a similar one you did on vSphere. Please also provide a summary of the virtual networking being done with OpenStack in your own words and roughly how it works.
