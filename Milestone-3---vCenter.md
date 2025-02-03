## Install vsphere

Attach the vcenter iso to the xubuntu vm:

![image](https://github.com/user-attachments/assets/b2dd7fb8-a553-4d68-a379-74f83b55acb4)

Go to the new mounted location and run the following command:

```
The UI installer should be under: VMware VCSA/vcsa-ui-installer/lin64

> ./installer
```

## Stage 1

Use default for everything, and you can also use the below screenshot for reference:
 
![image](https://github.com/user-attachments/assets/0161bafe-8e25-4aab-9cc9-49b3c7b3bc01)

Note: This will take a few minutes to finish.

## Stage 2

Again follow default options and you can use the below screenshot for reference:

![image](https://github.com/user-attachments/assets/0bb5ddf7-4504-49ab-bcbb-236fe708ad66)

Now we are able to login into vcenter using `administrator@vsphere.local`:

![image](https://github.com/user-attachments/assets/fef2b434-301f-4c39-bd6f-221cad2047d7)

## vcenter

Right click and create a new datacenter:

![image](https://github.com/user-attachments/assets/05ae66ac-ea84-4adc-a7d3-aba6252bbe9f)

Then you are able to add the ESXI host to the Datacenter:

![image](https://github.com/user-attachments/assets/33c863a1-6f26-42b0-9a39-646d98f90e0f)

Leave everything to default:

![image](https://github.com/user-attachments/assets/0bbb9dc4-e0c8-4783-bc48-8a4a3f55625d)

It should looks like this at the beginning:

![image](https://github.com/user-attachments/assets/c1f9a115-4f86-4b4a-a3d6-793bb72bbd87)

Then after few seconds the VMs in ESXI should show up:

![image](https://github.com/user-attachments/assets/251e9304-ca97-4180-b465-f4390d83d28d)
