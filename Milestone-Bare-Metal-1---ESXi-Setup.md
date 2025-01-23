# ESXI Installation

Attach the bootable USB to the server, and then login to IPMI. After that we will go to Remote Control and select iKVM. Restart the server and boot from the attached USB. The screenshots below show the process:

![image](https://github.com/user-attachments/assets/fedc0d6d-62f7-46ee-a887-500c057a9d40)

![image](https://github.com/user-attachments/assets/4d998e44-54ad-49df-9c24-872924dac8b5)

This should start the installation of ESXI, and when its done we will get something similar to the following:

![image](https://github.com/user-attachments/assets/393c6c07-9d8c-4a98-8bd1-e31dbac013f1)

Now we are able to login to our ESXI IP Address directly:

![image](https://github.com/user-attachments/assets/3110138d-8947-4e7b-85a3-6cb01308065f)

**Note: You can set the ESXI IP manually by pressing F2 and modify the interface**

From Storage, I created two new datastore:

![image](https://github.com/user-attachments/assets/f34661b1-f00c-4f34-81d7-77c598f951d7)

Then saved some ISOs in the second datastore that I created:

![image](https://github.com/user-attachments/assets/6561d8c6-1315-491a-ae5d-281513e0dab4)

## Virtual Switch

Created a new virtual switch called 480-WAN:

![image](https://github.com/user-attachments/assets/3e734561-03a6-40ba-aa63-a7e82f3c2f31)

![image](https://github.com/user-attachments/assets/98d4db4a-f465-40e9-a7ce-82dd33d20421)

## Creating VMs

I will create first a vm for my firewall and call it 480-fw:

![image](https://github.com/user-attachments/assets/c0adb5e7-3372-4441-ba6f-6cf840ba3dd5)

**Note: make sure to add another network adapter if you only have one attached to it**

Everything left to default and the changes are highlighted below:

![image](https://github.com/user-attachments/assets/8f20d9d6-85f6-4c54-8a2b-d8efccf44275)

Now we will need to select the ISO image from our datastore:

![image](https://github.com/user-attachments/assets/1dbee3ba-3d04-41b4-8ce8-d631d2774cf3)

This should be enough to start the VM.

# 480-fw

First start by running this command:

```
$ install image
```

Next we will need to delete the pre-defined interfaces and redefine them:

```
$ configure
# delete interfaces ethernet eth0 hw-id
# delete interfaces ethernet eth1 hw-id
# commit
# save
# show interfaces
```

Configure DHCP for eth0:

```
# set interfaces ethernet eth0 address dhcp
# set service ssh listen-address 0.0.0.0
# commit
# save
# exit
(poweroff)
```

Take a snapshot and then change the second network adapter to 480-WAN:

![image](https://github.com/user-attachments/assets/77c22bb1-4b20-4ae5-97f4-d3717b338e67)

After that boot the VM again. Now we will set the IP Address manually for the interfaces:

```
$ configure
# delete interfaces ethernet eth0 address dhcp
# set interfaces ethernet eth0 address 192.168.3.16/24
# set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
# set interfaces ethernet eth1 address 10.0.17.2/24
# commit
# save
```

You can set a description for an interface like this:
```
# set interfaces ethernet eth1 description 480-WAN
```

Configure DNS:

```
# set system name-server 192.168.4.4
# set system name-server 192.168.4.5
# set service dns forwarding listen-address 10.0.17.2
# set service dns forwarding allow-from 10.0.17.0/24
# set service dns forwarding system
# set nat source rule 10 source address 10.0.17.0/24
# set nat source rule 10 outbound-interface eth0
# set nat source rule 10 translation address masquerade
# commit
# save
```

# xubuntu

Create a new VM similar using the same steps from before but make sure it matches what I have in the screenshots:

![image](https://github.com/user-attachments/assets/898afb3b-5503-4112-8384-2dd25b234d18)

Make sure to configure the network interface (nothing new here) and then in a terminal run the following commands:

```
$ wget https://raw.githubusercontent.com/gmcyber/RangeControl/refs/heads/main/src/scripts/base-vms/ubuntu-desktop.sh
$ chmod +x ubuntu-desktop.sh
$ ./ubuntu-desktop.sh
```

Add a new user:
```
# useradd vx
# passwd vx
# usermod -a -G sudo vx
```

![image](https://github.com/user-attachments/assets/5e4d659f-0380-4c1e-9c44-6662478c606e)
