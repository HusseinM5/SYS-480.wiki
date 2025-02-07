## Install ADCS

Run the following commands to install and configure ADCS [(Source)](https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority?view=windowsserver2025-ps):

```
> Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools

> Install-AdcsCertificationAuthority -Credential (Get-Credential) -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key  Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA512 -ValidityPeriod Years -ValidityPeriodUnits 5 -CACommonName "mohammed-DC1-CA"
```

*Note: You will have to reboot after that*

![image](https://github.com/user-attachments/assets/b83342a0-e303-457a-9826-74028d6f884e)


## Prepare DC

Use the following screenshot to create these new OUs, Users, and Groups:

![image](https://github.com/user-attachments/assets/0e1a8b43-2024-4940-800a-df1ff948db9a)


## vCenter

From the left side menu, go to System configuration and then add your AD:

![image](https://github.com/user-attachments/assets/b183b89d-203f-483d-ae7a-a1ab5a6c56f5)

*Note: reboot vCenter after that*

After that run this command on xubuntu and save the certificate in a file:

```
$ openssl s_client -connect dc1.mohammed.local:636 -showcerts
```

Now we will add the Identity source similar to this screenshot:

![image](https://github.com/user-attachments/assets/346f4bad-d428-420e-8bf7-e4036b624556)

Add our group the Administrators group in SSO:

![image](https://github.com/user-attachments/assets/d0db97f5-dcf9-487b-bbe0-3b59e5ee9b29)

*Note: you might need to add your domain admin account if the group doesn't work*

Now we are able to login using our AD credentials:

![image](https://github.com/user-attachments/assets/0c7d069b-6803-4198-9ec9-20c353043c28)


## Licenses

I was able to add and assign the provided licenses at the start of this lab:

![image](https://github.com/user-attachments/assets/6145ce1e-0294-492a-be9f-dc77e61ab85e)

![image](https://github.com/user-attachments/assets/821dae5a-1bb2-4872-a60c-207c4a5d0f85)


## Other issues

I didn't have an issue with integrating AD and vCenter, because I checked my Date & Time match on both. Here is a good resources for that:

- https://blog.ukotic.net/2020/08/20/configure-ntp-time-source-on-vcenter-server-7-vcsa/
- https://serverfault.com/questions/294787/how-do-i-force-sync-the-time-on-windows-workstation-or-server
