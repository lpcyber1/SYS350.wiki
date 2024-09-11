# Setup
## Add Server 19 and VCSA ISOs to DataStore 2 and make base for Windows Server 2019
* On your workstation, browse to the Cyber-Share drive then navigate to X:\ISOs\F24\SYS-350 and find the vCenter and Windows Server ISOs to download (`VMware-VCSA` and `SERVER_EVAL`)

![image](https://github.com/user-attachments/assets/5d3d5c73-1ba3-4c8a-af21-a8c2c3d687f7)

* Just like before, upload those to your vSphere's datastore with the datastore browser using the `upload` option

![image](https://github.com/user-attachments/assets/16fed19e-ac51-47cc-877b-d6660e05312e)

* Once the Windows Server ISO upload is done, create a new VM called `DC1-yourname` on `VM Network` for now. Give it 2 CPUs and 6-8 gb of ram (I went with 8 to be safe), leave the storage the default but make sure it is thin provisioned

![image](https://github.com/user-attachments/assets/b1bb2535-3884-441a-9c0d-bb656d8ec629)

* 


## DC1-350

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
