## Setting static IP using Netplan on Ubuntu:
* `Sudo vi /etc/neplan/00-installer-config.yaml` Opens the config file
* Example: 
> network: 
>   version: 2
>   ethernets:
>     ens160:
>       dhcp4: false
>       addresses: [10.0.5.12/24]
>       gateway4: 10.0.5.2
>       nameservers:
>         addresses: [10.0.5.5]

***
## hostname with cloud.cfg:
`hostnamectl set-hostname docker01-bryan`
`Vi /etc/cloud/cloud.cfg` set preservehostname to true
`Vi /etc/hosts` Update hosts file
> 127.0.0.1   localhost
>127.0.0.1  docker01-bryan
> 
>  The following lines are desirable for IPv6 capable hosts
>
> ::1     localhost ip6-localhost ip6-loopback
> ff02::1 ip6-allnodes
> ff02::2 ip6-allrouters

***
## Add sudo user + disable root ssh
`usermod -aG sudo username`

***
## Installing Docker:
Steps 1-3: [Docker installation](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

Step 1: [Docker-Compose Installation](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04)

***
Hello SYS265 - `docker run --rm archlinux:latest /bin/echo "HELLO SYS265"` pulls down an archlinux based docker image, invokes it in a container, and runs /bin/echo "HELLO SYS265 '' before deleting the container.
List docker images: `docker images`
Docker Arch linux container commands:
1. Print out the current version of Ubuntu on docker01. `cat /etc/lsb-release`
2. Print out the current version of docker01's linux kernel. `echo "Current Kernel is:$(uname -a)"`
3. Print out the kernel being used by the Ubuntu container. `docker run -it archlinux /bin/uname -a`

***
Wordpress: [Wordpress install](https://docs.docker.com/compose/wordpress/)




