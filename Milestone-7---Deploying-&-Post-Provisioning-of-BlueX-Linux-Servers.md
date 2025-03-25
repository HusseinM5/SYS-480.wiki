## Create Rocky base VM

Nothing special here, it's the same steps as the previous labs. We are just creating a new VM and create a snapshot for. Here is the configuration for it:

![image](https://github.com/user-attachments/assets/9d27023e-d6a6-4ff7-97b0-0fa9fe4fa543)

Just make sure to use `thin provision` and go through the normal installation process. After you are done with that run the following commands after which is a script to prepare the system:

```
$ wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
$ sudo bash rhel-sealer.sh
```

After all of that stop the VM and take a snapshot and call it "Base".

## 7.2 DHCP on fw-blue1 and a static (or dynamic) route on 480-fw

On 480-fw run the following commands to set a static route:

```
$ configure
# set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
# commit
# save
```

![image](https://github.com/user-attachments/assets/e492e6f9-601f-4ab2-8bad-e888e5e42c0e)


Now run this ansible playbook to create a DHCP pool

```
$ ansible-playbook -i fw-blue1-vars.yml --ask-pass vyos-blue.yml
```

![image](https://github.com/user-attachments/assets/2eb25eb3-b061-41a6-9899-30039a98d59a)

![image](https://github.com/user-attachments/assets/d71ce245-5c6f-4480-96af-169709a60f9f)

Now just create the three rocky linked clones and the SSH Key which will be used later in other playbooks.

## 7.3 & 7.4

This part was demonstrated in the video, the anisble playbooks used can be found [here](https://github.com/HusseinM5/SYS-480/tree/main/ansible):


