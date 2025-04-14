## Create New DC

1- Using the base image of the windows server create a linked clone and call it `dc-blue1`. This could be done using the `480driver.ps1`

2- After that change the network adapter to `BLUE1-LAN`

3- Start the VM, and then use the 6th option in `480driver.ps1` to set the new network configuration.

![image](https://github.com/user-attachments/assets/7e2ba294-4a68-488a-9b5a-f4c21a8fa92b)


4- Reboot & set the Administrator password

![image](https://github.com/user-attachments/assets/b4a3838e-260c-4677-8325-a6fc94be4fd6)


## Ansible Playbook

The next step is to use the `windows.yml` inventory and the ansible playbook (`windows-playbook.yml`). You can run it using this command:

```
$ ansible-playbook -i windows.yml windows-playbook.yml --ask-pass
```

You should see something like this:

![image](https://github.com/user-attachments/assets/694c71ae-220f-4475-aa0a-c84560083255)

Then you can ssh using `deployer` and run the following commands:

```powershell
> hostname
> whoami
> Get-ADGroupMember -Identity "Domain Admins"
> Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=BLUE1,DC=BLUE1,DC=LOCAL' | Format-Table Name,DistinguishedName
```

This is the result:

![image](https://github.com/user-attachments/assets/fd30e072-4315-48c7-84d2-19a6f2f752dd)


## Troubleshooting

If you get an error related to not able to find the Active Directory Web Services when running the ansible playbook, then just need to execute the playbook again. I am guessing there is a timing issue as the reboot delay finished and the services have yet to start. Here is what the error looks like:

![image](https://github.com/user-attachments/assets/755f4696-e591-47d7-8391-8b6cf0198032)
