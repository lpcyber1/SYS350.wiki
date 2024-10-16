## Task 1: NFS File Share on Host

## Task 2: Another NFS Datastore for VMs

Part 2: Roles



## Deliverables
* Deliverable 1.  Provide a screenshot similar to the one below that shows the NFS properties of your NFS share.
* Deliverable 2.  Provide a screenshot similar to the one below that shows the uploaded file in your NFS share.
* Deliverable 3 Take a screenshot similar to the one above showing the second NFS Datastore
* Deliverable 3.5: Take a screenshot of your new VM like the one below
* Deliverable 4  Login as alice and demonstrate you are limited to the VM placed in the alice folder.  Provide a screenshot similar to the one below.
* Deliverable 5.  Provide a screenshot demonstrating that Bob's Take snapshot option is grayed out.
* Deliverable 6.  Ok, we've decided that the Virtual Machine console user role has far too much power.  Figure out how to clone the role, name it something like "Virtual Machine console no power user".  Edit this cloned role such that those assigned that role will not be able to perform power operations.  Change the permissions for share-vms so that the restricted user group gets your new limited role.  Provide a screenshot of Charlie's VM with the PowerOn, Off actions disabled.

* Deliverable 7.  Provide a link to your tech journal that details how you created a new NFS datastore and how Permissions are applied to folders (and objects) in vSphere.

* Deliverable 8.  Cover any issue you had in the completion of the lab.  Consider the security implications for NFS (version 3 in particular).