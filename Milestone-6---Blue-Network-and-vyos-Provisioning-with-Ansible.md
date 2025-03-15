## 6.1 BlueX Networking

I created the Get-IP function, which allows you to get the IP Address of all the available adapters on a VM:

![image](https://github.com/user-attachments/assets/1a940cf6-e718-44a2-8389-e9073f2e95d8)

The New-Network function takes the name of the virtual network and create the virtual switch and the portgroup (The video demonstrate that):

![image](https://github.com/user-attachments/assets/ff7dda20-885a-4b47-a74b-7ec481aa7b0a)

## 6.2 blueX-fw and more utility functions

I created a new linked clone of my 480-fw using the old module:

![image](https://github.com/user-attachments/assets/70943a66-4b90-41ef-aa6a-2bb9698210b2)

The demo goes over more on the functions related to starting the VM and also setting the network adapters of the VM.

## 6.3 Ansible Ping

First install the required packages and ansible:

```
$ sudo apt install sshpass python3-paramiko git
$ sudo apt-add-repository ppa:ansible/ansible
$ sudo apt update
$ sudo apt install ansible
$ ansible --version
```

Then create a file called `~/.ansible.cfg` and save the following in it:
```yaml
[defaults]
host_key_checking = false
```

Now create a new file which would contains the variables needed to connect to the `blue1-fw`

![image](https://github.com/user-attachments/assets/b6be7701-b117-4524-831e-84d6062496b2)

(Note: make sure to update the IP and MAC addresses)

So now you can use the following command to send a PING task:

```
ansible vyos -m ping -i fw-blue1.txt --user vyos --ask-pass
```
![image](https://github.com/user-attachments/assets/5003bc10-ead4-43df-9387-3a7db30cfcf9)

## 6.4 Vyos Configurations

First I got a copy of `/config/config.boot` from the vyos system, similar to Devin's video I called "config.boot.j2" which can be found [here](https://github.com/HusseinM5/SYS-480/blob/main/ansible/vyos/config.boot.j2). This is a modified version that only works based on the variables in `fw-blue1.txt`

Next is to create the playbook which was taken from Devin's video:

![image](https://github.com/user-attachments/assets/dc1408d1-7db4-48a1-8e67-134ae399af3d)

Get-IP Before:

![image](https://github.com/user-attachments/assets/86068feb-3f3f-4600-826f-3d99ae408d11)

Run the playbook:

![image](https://github.com/user-attachments/assets/727f6926-376b-408a-b820-69e008b400fb)

Get-IP After:

![image](https://github.com/user-attachments/assets/cf9eafce-1f79-43cd-a2af-034c617144ff)

## Troubleshooting 

I had an issue with hashing the password, it seems `passlib` was not installed so I had to run the following commands to get the playbook to work:

```
$ sudo apt-get install python3-pip
$ pip3 install passlib
```