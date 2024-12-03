## Parent Disk
* Downloaded iso from class web server, created VM and ran the base VM sealer script from Devin's github 

![image](https://github.com/user-attachments/assets/25540c7e-4a9b-4707-a19f-331e98597f9c)

* Found the VHD of my base VM and set the read only permissions 

![image](https://github.com/user-attachments/assets/08b659e6-4a51-493f-b4cd-1cc6a4ff0eaf)

## Child Disk
* Created a new hard disk for sonofubuntu to use with the following options

![image](https://github.com/user-attachments/assets/f285e80f-912d-49f6-8e1f-a80100db048d)

![image](https://github.com/user-attachments/assets/771a39e7-ba40-4b65-843f-8d412c9b83a7)

![image](https://github.com/user-attachments/assets/e7e8cd84-5fbe-4b6f-acf5-68f5a262d58b)

![image](https://github.com/user-attachments/assets/ad36f0da-1821-449c-88e3-e2be1e9d057b)

* Went on to create sonofubuntu VM and attached the created hard disk to it

![image](https://github.com/user-attachments/assets/3139b14f-acb8-4bc5-aeff-8c15a2c924d1)

## Automation
* Downloaded iso for Rocky from class web server

![image](https://github.com/user-attachments/assets/d45a3254-e1f0-4591-8a95-dfe3035f110d)

* Created base VM for it, and ran sealer script

![image](https://github.com/user-attachments/assets/52e63e2c-4481-4cd5-90e1-a0d1ae53e75b)

![image](https://github.com/user-attachments/assets/9941fe19-60c3-4b80-8360-00dba4aba541)

## Deliverables

### Deliverable 1.  Hunt down the VHD file associated with your Ubuntu Base Image and give that file read only permissions. Provide a screenshot similar to the one below.

![image](https://github.com/user-attachments/assets/08b659e6-4a51-493f-b4cd-1cc6a4ff0eaf)

### Deliverable 2. Provide a screenshot similar to the one below that shows ‘sonofubuntu’ running as well as the very tiny difference disk attributes similar to the screenshot below.

![image](https://github.com/user-attachments/assets/ea3d5e4b-919f-46ff-8f62-7c6872a95a07)

### Deliverable 3.  stop sonofubuntu

![image](https://github.com/user-attachments/assets/574494ff-ffd4-49ff-9136-106af31fe4bf)

### Deliverable 4.  take a checkpoint of sonofubuntu called snapshot1

![image](https://github.com/user-attachments/assets/fe7915eb-a3a4-47cd-a049-0beddb34dc67)

### Deliverable 5.  start sonofubuntu

![image](https://github.com/user-attachments/assets/9791b9a5-d640-4d87-953e-40b32e431f14)

### Deliverable 6.  switch sonofubuntu to another network

![image](https://github.com/user-attachments/assets/245353f5-3d55-4378-b78d-dc19440b670f)

### Deliverable 7.  Create a new Base VM using an OS that is not Ubuntu. Research & write a script to automate the creation of a Linked Clone of your new OS base image using Powershell. Provide a screenshot of your successful script/command(s) and a screenshot of your running OS and the virtual properties of your child disk.

![image](https://github.com/user-attachments/assets/e7e27479-dd86-449f-ba7f-5263c57004e1)

![image](https://github.com/user-attachments/assets/fc7e6efd-295e-4cf4-b468-349f00e263bd)

![image](https://github.com/user-attachments/assets/3d39ba23-bfa5-4fbd-aa9a-e18c255a51f7)

![image](https://github.com/user-attachments/assets/d56fde51-f107-4de2-af2a-fb739eeb6944)

* [Link to code](https://github.com/lpcyber1/SYS350/blob/main/Clone-VM.ps1)
### Reflection
* I would say that I like vCenter the most for sure, but Pyvmomi I am not a huge fan of. I liked Powershell the most with how straight forward all of the commands were with the HyperV module. Scripting the creating of a linked clone was also way easier to do. The only part about it that is troubling is creating the differencing disk that the VM will use. 