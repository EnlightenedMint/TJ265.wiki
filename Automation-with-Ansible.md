Issue 1: Couldn't get controller to use domain.

Fix: Add `search: [ domain.name ]` to 00-installer-config.yaml under the nameservers entry

***
### Installing Ansible:
`sudo apt install ansible sshpass python3-paramiko` - Installs Ansible

Create /etc/sudoers.d/sys265 on all Linux systems (file).

Add `deployer ALL=(ALL) NOPASSWD: ALL` to sys265

As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id `ssh-copy-id -i ~/.ssh/mykey user@host
`, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.

***

### First run:
Setup the following directory hierarchy and inventory file on controller-yourname.  The assumption is that ansible1-yourname and ansible2-yourname resolve via DNS.  Run the first ansible ping.  
[Image 1](https://imgur.com/a/INeXIXV)

***
### webmin playbook installation: (https://galaxy.ansible.com/)

Configure the inventory so that ansible2 is in the webmin group.  Create a playbook called webmin.yml within the roles directory that has the displayed content.  Don't use tabs, use two spaces for indentation.
[Image 1](https://imgur.com/a/WJdMn8f) Setting up a-galaxy
[Image 2](https://imgur.com/a/hyw5a5V)

Execute playbook: `ansible-playbook -i inventory.txt roles/webmin.yml`

***


### Windows Automation:
Set Powershell to be the Default Shell for SSH:
`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`

`New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force `

Update your inventory file to add a new group called windows with mgmt01-yourname as the host in that group.  Also include the variables associated with that group [windows:vars].
> [windows]

>mgmt01-bryan

>[windows:vars]

>ansible_shell_type=powershell

Add wks1 to your inventory under the windows category and rerun the win_ping.  You will likely get an error. You can fix this in one of two ways.  The first would be to ssh into wks1 first and accept the key. The second would be to ignore unknown hosts and you would do so by adding the following file to the directory in which you are running your ansible commands. [CFG](https://imgur.com/a/L2yzrs1)

***
### Software deployment using win_chocolatey:
Construct a new playbook within the roles directory called [windows_software.yml](https://imgur.com/a/bwIVEqo)

