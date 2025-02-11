## Configure PowerCLI and Ansible

Run the following commands which are based on Devin [work](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies/)

```
(Ansible)

$ sudo apt install sshpass python3-paramiko git
$ sudo apt-add-repository ppa:ansible/ansible
$ sudo apt update
$ sudo apt install ansible
$ ansible --version

$ cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

```
(PowerCLI)

$ sudo snap install powershell --classic
$ pwsh
$ Write-Host $PSVersionTable
$ Install-Module VMware.PowerCLI -Scope CurrentUser
$ Get-Module VMware.PowerCLI -ListAvailable
$ Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
$ Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

You can now connect to vCenter through the command line:

![image](https://github.com/user-attachments/assets/3eb4eb7d-c30d-4ff1-ba90-fe45c4100175)

List available VMs using `Get-VM`:

![image](https://github.com/user-attachments/assets/5ae5daec-ec8a-45af-970c-b3464ce2a36e)

The commands below will allow you to create a link VM and use it to deploy a new VM:

```powershell
$vm=Get-VM -Name <VM name>
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$vmhost = Get-VMHost -Name <ESXI IP>
$ds=Get-DataStore -Name <datastore name>
$linkedname = "{0}.linked" -f $vm.name
$linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newvm = New-VM -Name <Set the new VM name> -VM $linkedvm -VMHost $vmhost -Datastore $ds
```
You can create a snapshot of the new VM and also delete the linked clone using the following two commands:
```powershell
$newvm | new-snapshot -Name "Base"
$linkedvm | Remove-VM
```
This is how it should looks like:

![image](https://github.com/user-attachments/assets/0863ce1d-aa07-4921-9115-b702eac39fb1)

And you will be able to see the base vm:

![image](https://github.com/user-attachments/assets/e36fe1ee-355e-455b-910f-9a4ca64b31de)

This is my cloner script:

![image](https://github.com/user-attachments/assets/0cf771b3-2b3b-4ccb-80c2-b6abb5237ff1)

## Configure Ubuntu server

Install Ubuntu server ISO from [here](https://ubuntu.com/download/server) Then upload it to your datastore:

![image](https://github.com/user-attachments/assets/593194f5-b0e9-4a20-abd7-d7c3ff658c38)

After that create a new VM using that ISO:

![image](https://github.com/user-attachments/assets/346e8456-033f-4aa9-b2d6-b3613fb49607)

I used default settings, but you can take a loot at all the configuration in this screenshot:

![image](https://github.com/user-attachments/assets/338e8ef5-7d4d-495b-a40c-81714970b6db)

**Note: You will notice, I set my network adapter to use 480-WAN and that's just to get a new DHCP IP Address directly**

Now create two folders `BASEVM` and `PROD` and move the VMs correctly

![image](https://github.com/user-attachments/assets/c1bfd06e-b049-4458-a809-92464f8ccccf)

Follow Devin's notes on creating the Ubuntu server from [here](https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/) nothing special in this step, just make sure to install OpenSSH, create a user called `rangeuser` and when you are in disable IPv6. After that shutdown the VM and create a new snapshot and it should be ready for cloning. I used my cloner script to crate a new VM called "awx" which was able to get an IP Address from the DHCP server.

Make sure to set the interface to use DHCP:

![image](https://github.com/user-attachments/assets/e808bfae-d2c5-40cc-aceb-8114f081831d)

Cloner on ubuntu server:

![image](https://github.com/user-attachments/assets/3694f695-87f6-49c4-9caa-dfdad42cda6f)

![image](https://github.com/user-attachments/assets/499847ab-389e-4875-b1bd-3b66e6800228)

DHCP is working as expected:

![image](https://github.com/user-attachments/assets/0ab6aba7-d372-47a2-85a0-ee15232f2e8c)

