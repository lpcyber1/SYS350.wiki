## Task 1: NFS File Share on Host
* To add a NFS File share to my vcenter environment, right click your datacenter and hover over storage to select `New Datastore`

![image](https://github.com/user-attachments/assets/f8ae6e2a-4299-4a97-967b-9e1ad3ffa742)

* Select NFS

![image](https://github.com/user-attachments/assets/9d1066a9-bc66-4e7d-a710-0358177cd25f)

* Select version 4.1

![image](https://github.com/user-attachments/assets/56e06281-136a-4794-bdb2-c84b28a7aaa5)

* Enter the name, IP, and filepath for the share

![image](https://github.com/user-attachments/assets/ea7735aa-f7d1-40b7-91ed-38fc0161b225)

* No authentication

![image](https://github.com/user-attachments/assets/fe81dbd4-8508-4148-846e-4a3ac776c81c)

* I already mounted the share, so you would select to add it to your super micro server and hit complete to finish

![image](https://github.com/user-attachments/assets/4e8ba69a-db94-4d6d-aab7-82c43036a568)

* To add a file, I opened a terminal and wrote `echo "Liam Pauls file" >> Super27.txt` then went back to vcenter and clicked `upload file`

![image](https://github.com/user-attachments/assets/b3e21141-7cc5-47bc-baf0-ab0616ac777a)

* If it fails, make sure to add your vcenters root certificates to your browser and try again

![image](https://github.com/user-attachments/assets/4219eedf-1d99-46cf-8896-47f8fcb4f5d2)

![image](https://github.com/user-attachments/assets/edd20461-88e6-4ec0-a1c3-fe30a9576d5c)

## Task 2: Another NFS Datastore for VMs
* Repeated the steps I showed before and made another NFS datastore 

![image](https://github.com/user-attachments/assets/3a732a39-d90e-4a18-99a6-cb0b6e6cd034)

* Made a new VM from my template

![image](https://github.com/user-attachments/assets/915a707c-394c-4300-a791-7202ea6b8d8b)

![image](https://github.com/user-attachments/assets/1eea4303-ad0c-4a6f-8ec0-4f8eebee318c)

## Part 2: Roles
* Created a VM folder for rbac by right clicking my datacenter and hovering over New Folder to select New VM adnd Template Folder

![image](https://github.com/user-attachments/assets/f2f7175b-467b-44ca-96af-c2e8612db131)

![image](https://github.com/user-attachments/assets/15292fee-07a5-479c-80eb-efa88b896518)

* Hopped on my DC and created the proper user accounts, then made the groups and added users to respective groups

![image](https://github.com/user-attachments/assets/ae15b188-79ba-4835-aa09-9bb328ba8499)

![image](https://github.com/user-attachments/assets/55763d5a-d990-472a-ac09-d6c7fa2822fc)

* Added permissions to the `alice` folder

![image](https://github.com/user-attachments/assets/de038c3c-a282-429e-a652-c0b1d59b5c47)

* Added permissions to the `shared-vms` folder

![image](https://github.com/user-attachments/assets/8c528f6d-5b16-486e-8984-22fb4e16257e)

* Cloned the console user role in the administration tab

![image](https://github.com/user-attachments/assets/8efb38cd-e6ab-4f01-b570-59c9b63437db)

* Selected to edit that role and unchecked the power on and power off boxes to take away those permissions

![image](https://github.com/user-attachments/assets/be9e9343-13e6-4c41-9d4c-93e0c884f6c1)

* Edited the permissions the restricted users had 

![image](https://github.com/user-attachments/assets/c3f3a69e-3f43-4191-bca7-1b3a07c9db1a)

## Deliverables
* Deliverable 1.  Provide a screenshot similar to the one below that shows the NFS properties of your NFS share.

![image](https://github.com/user-attachments/assets/9911bb2b-0a19-46df-9b55-ff216454693d)

* Deliverable 2.  Provide a screenshot similar to the one below that shows the uploaded file in your NFS share.

![image](https://github.com/user-attachments/assets/66c2c4db-1ba3-46ee-b252-034934128ce4)

* Deliverable 3 Take a screenshot similar to the one above showing the second NFS Datastore

![image](https://github.com/user-attachments/assets/17f4433d-7367-48dc-adce-123982bbe68f)

* Deliverable 3.5: Take a screenshot of your new VM like the one below

![image](https://github.com/user-attachments/assets/08d16164-71f1-4292-9c34-d7d7ac798289)

* Deliverable 4  Login as alice and demonstrate you are limited to the VM placed in the alice folder.  Provide a screenshot similar to the one below.

![image](https://github.com/user-attachments/assets/e033932b-34d2-46c3-91c0-8a768fe88169)

* Deliverable 5.  Provide a screenshot demonstrating that Bob's Take snapshot option is grayed out.

![image](https://github.com/user-attachments/assets/a33b9c6c-e215-4bd8-ada4-cf2cdb1dc392)

* Deliverable 6.  Ok, we've decided that the Virtual Machine console user role has far too much power.  Figure out how to clone the role, name it something like "Virtual Machine console no power user".  Edit this cloned role such that those assigned that role will not be able to perform power operations.  Change the permissions for share-vms so that the restricted user group gets your new limited role.  Provide a screenshot of Charlie's VM with the PowerOn, Off actions disabled.

![image](https://github.com/user-attachments/assets/e16bb394-b82a-43e6-9668-2558548cc808)

* Deliverable 7.  Provide a link to your tech journal that details how you created a new NFS datastore and how Permissions are applied to folders (and objects) in vSphere.

[Storage and Roles](https://github.com/lpcyber1/SYS350)

* Deliverable 8.  Cover any issue you had in the completion of the lab.  Consider the security implications for NFS (version 3 in particular).

I really didn't have many issues with the completion of the lab. One main problem I had was when mounting the second NFS storage, I had the file path wrong and was worried that the server was down. But quickly realized after peaking at the lab doc it was just an error on my part. This lab was a really good dive into how the Active Directory groups from Windows integrate into vCenter. From a security standpoint, without authentication I think this can be a little risky like how we did with the lab because there was nothing denying us from just simply adding it. We didn't have to enter any credentials at all. But I believe NFS is extremely useful when using a NAS to have Network Attached Storage for your production environment in a workplace. 