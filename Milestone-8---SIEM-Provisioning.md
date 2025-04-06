## New VM

I first created a new VM using the 480-utils module and called it `splunk`

## Splunk installation

Rayan gave us the commands to install the Splunk packages:

```
Splunk Enterprise - Debian
wget -O splunk-9.4.1-e3bdab203ac8-linux-amd64.deb "https://download.splunk.com/products/splunk/releases/9.4.1/linux/splunk-9.4.1-e3bdab203ac8-linux-amd64.deb"

Universal Forwarder - Debian 64 bit
wget -O splunkforwarder-9.4.1-e3bdab203ac8-linux-amd64.deb "https://download.splunk.com/products/universalforwarder/releases/9.4.1/linux/splunkforwarder-9.4.1-e3bdab203ac8-linux-amd64.deb"
```

You will also need the Linux Add-on which can be downloaded from [here](https://splunkbase.splunk.com/app/833)

![image](https://github.com/user-attachments/assets/7852f05f-66f8-4d6f-9f71-b15f48346005)

## SIEM playbook

Run the following command to deploy Splunk:

```
$ ansible-playbook -i inventory.yml splunk-setup.yml --ask-pass -K
```

![image](https://github.com/user-attachments/assets/f376e05a-c8dd-41e6-92a2-46209ce93f60)

Then you can access it from https://10.0.5.200:8000:

![image](https://github.com/user-attachments/assets/824be4eb-0481-4594-8c09-832601a72082)

## Forwarder installation

I used the deployed ubuntu-1 vm from the previous lab, just to speed things up. So all you need to do is to run this command to deploy the Forwarder on it:

```
$ ansible-playbook -i inventory.yml forwarder-setup.yml
```

![image](https://github.com/user-attachments/assets/34e8bbb6-9dc9-4a0a-829f-99b5c3ece380)

In a few minutes you will start seeing data in Splunk Search:

![image](https://github.com/user-attachments/assets/fa1fe04c-f567-4981-91f1-1de191cb2057)


## Playbooks and other files

You can find all of the needed files and playbooks in [here](https://github.com/HusseinM5/SYS-480/tree/main/ansible/splunk)