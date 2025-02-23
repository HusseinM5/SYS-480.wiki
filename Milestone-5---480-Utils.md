## Install vscode

Run the following command to install vscode:
```
$ sudo snap install code --classic
```

## Configure Git

Not much to go over as I have documented this in another wiki. We are going to use the SSH option, which Github already have a good documentation about it [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

## Configure Powershell

First we will need to create the module manifest:
```
> New-ModuleManifest -Path .\480-utils.psd1 -Author '<name>' -CompanyName '<name>' -RootModule '480-utils.psm1' -Description '<description here>'
```

Then adjust and run the following command to add the path for your modules 
```
> $env:PSModulePath = $env:PSModulePath + ":<path here>"
```