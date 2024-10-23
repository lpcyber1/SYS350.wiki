## Requirements 

### Add 2 new networks on your host- DMZ and MGMT
* Powered down my pfsense firewall, and added 2 more network adapters for the other networks

![image](https://github.com/user-attachments/assets/b023b8dd-bb84-44ec-b19e-c6f1baeb0a42)

* Set the gateway addresses of my MGMT (10.0.19.2/24) and DMZ (10.0.18.2/24) networks 

![image](https://github.com/user-attachments/assets/0a597d32-07e1-46e7-833b-d2d939f4845e)

### Clone Rocky Template to 2 new servers: web01-yourname and web02-yourname
* Folder view

![image](https://github.com/user-attachments/assets/96655509-bf69-4b81-9f26-8aa80a272797)

* Set IP and hostname then created index.html page for web01 and web02

![image](https://github.com/user-attachments/assets/53603a55-f953-4326-b4e5-0d8123d0bc39)

![image](https://github.com/user-attachments/assets/8e4f96f2-ff69-49f5-948c-7449ce4e88ab)

### Clone Ubuntu Template for 2 new servers: Backup01-yourname and Monitor01-yourname
* Folder view

![image](https://github.com/user-attachments/assets/8da685cc-43f0-4b7e-8bf7-05ce3e0e46ab)

### Configure Firewall settings
* LAN (350-internal) Rules

![image](https://github.com/user-attachments/assets/17d0e7a3-81f3-4bdc-9e24-57f78888ad6a)

* OPT1 (DMZ) Rules

![image](https://github.com/user-attachments/assets/867a5fdb-780a-46c1-8fdb-985e01014991)

* OPT2 (MGMT) Rules

![image](https://github.com/user-attachments/assets/75cdb432-527e-4486-8ae1-dbbbe8af7f20)

### Users/Roles
* Created proper groups and added users to those respective groups 

![image](https://github.com/user-attachments/assets/d8e31161-9945-455d-80ae-15e30cb9c87f)

![image](https://github.com/user-attachments/assets/099e45d2-d372-4e8c-9037-2457ab7f0759)

![image](https://github.com/user-attachments/assets/9d3ff75b-9249-4840-8f88-eea6c99e59b1)

* Set proper access, this shows that the sysadmin group has administrator role on my folder while the webdev group only has access to web01 and web02 as vm console users

![image](https://github.com/user-attachments/assets/1aaa07af-fee5-4d2e-9af5-905e51ea9e8e)

![image](https://github.com/user-attachments/assets/effbd6ad-4b92-49a6-9aff-4da37991785e)

## Video

[Milestone 7 Video](https://drive.google.com/file/d/1SBaIybd0ceAFEjxSyM7L6gtu1TkrNLpd/view?usp=sharing)