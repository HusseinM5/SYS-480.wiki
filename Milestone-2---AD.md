## Deploy new VM

Note: I didn't include this part as it is something I have done before, this also include booting the Windows server, because there is nothing new here. The only new thing here is actually to use this Powershell script to prepare the environment:

- https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1


## Configuring DC

First ssh into the DC using deployer:
![image](https://github.com/user-attachments/assets/6a344e99-2e34-4fa3-992f-1b61eba43704)

We can get all the avilable windows features using the `Get-WindowsFeature` command:

![image](https://github.com/user-attachments/assets/ab1c05af-b19e-4520-9030-44e721688448)

The next thing I did was to install ADDS and its management tools:

```
> Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

![image](https://github.com/user-attachments/assets/643b1cc3-3736-47c1-9de1-d8c13bca6cda)

To create a Forest run the following command:
```
> Install-ADDSForest -DomainName "mohammed.local"
```

![image](https://github.com/user-attachments/assets/62a565c6-b637-41a9-a3f6-8127a4953524)

## Configure DNS

You can configuring DNS using the bellow commands. It will install DNS first, then the zone and all the needed records:

```
> Install-WindowsFeature DNS -IncludeManagementTools
> Add-DnsServerPrimaryZone -NetworkId 10.0.17.0/24 -ZoneFile "17.0.10.in-addr.arpa.dns"
> Add-DnsServerResourceRecordA -CreatePtr -Name "vcenter" -ZoneName "mohammed.local" -AllowUpdateAny -IPv4Address "10.0.17.3"
> Add-DnsServerResourceRecordA -CreatePtr -Name "480-fw" -ZoneName "mohammed.local" -AllowUpdateAny -IPv4Address "10.0.17.2"
> Add-DnsServerResourceRecordA -CreatePtr -Name "xubuntu-wan" -ZoneName "mohammed.local" -AllowUpdateAny -IPv4Address "10.0.17.100"
> Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "dc1.mohammed.local"
```

![image](https://github.com/user-attachments/assets/81e4530e-c74a-41b4-8910-e0d605e9ee1a)

![image](https://github.com/user-attachments/assets/52a93929-bc99-494f-b1c3-56b3a6e22eab)

## Enable RDP

I used the following source to [enable](https://community.spiceworks.com/t/how-to-enable-rdp-in-windows-10/660798) RDP. Here is the command:
```
> Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0
```

## Configuring DHCP

First install DHCP:
```
> Install-WindowsFeature DHCP -IncludeManagementTools
> Restart-Service DHCPServer
```

Creating a DHCP scope and the information needed during the lease:
```
> Add-DHCPServerv4Scope -Name "MohammedDHCP-Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
> Set-DhcpServerv4Scope -ScopeId 10.0.17.0 -Name "MohammedDHCP-Scope" -LeaseDuration 1.00:00:00
> Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain mohammed.local -DnsServer 10.0.17.4 -Router 10.0.17.2
```

![image](https://github.com/user-attachments/assets/74a674ee-9e5a-4711-a95e-c2420f7bb722)

## Create DA & EA

Create user and add it to Domain Admins and Enterprise Admins group:

```
> $pw = Read-Host -Prompt 'Enter Password' -AsSecureString
> New-ADUser -Name mohammed-adm -AccountPassword $pw -PasswordNeverExpires $true -Enabled $True
> Add-ADGroupMember -Identity "Domain Admins" -Members mohammed-adm
> Add-ADGroupMember -Identity "Enterprise Admins" -Members mohammed-adm
```

![image](https://github.com/user-attachments/assets/10465aef-43f2-4f2e-b2b6-34cb3d7297b4)
