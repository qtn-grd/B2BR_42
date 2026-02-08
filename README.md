
*This project has been created as part of the 42 curriculum by qgairaud.*

# Born2beroot

![alt text](born2beroote.png)


## 🎯  _Description_

The purpose of this project is to discover, install, and configure a virtual machine.
It introduces the organization of a Linux operating system and the role of its core components, such as disk partitioning, firewalls, and security policies.
By exploring user and group management, this project highlights the importance of securing system access and permissions, as well as protecting the operating system from external threats.

## 📖  _Instructions_

While installing and configuring the virtual machine, we are required to discover shell commands and explore the operating system’s configuration files in order to understand where information and directives are stored.
Below is a summary of the main concepts and commands used throughout the project.

<details>

<summary> 😶‍🌫️ Click to see</summary>


### OS :

Set the system to use no graphical interface and verify:
- systemctl set-default multi-user.target
- systemctl get-default

Display system informations:
- uname -a 	# kernel name, version, architecture

Check hostname:
- hostname

Change hostname:
- hostnamectl set-hostname <newhostname>
then edit
- nano /etc/hosts


### USERS / GROUPS

Add or remove a user:
- adduser <user>
- userdel <user>

List all users:
- cat /etc/passwd   # including system users, human users have UID >= 1000

Check current user and groups:
- whoami
- id
- groups <user>

Add a group:
- addgroup <group>

List users in a group:
- getent group <group>

Add or remove a user from a group:
- usermod -aG <group> <user>   # -a: append, -G: secondary group
- deluser <user> <group>


### SUDO

Install sudo:
- apt install sudo

Grant sudo privileges to a user:
- usermod -aG sudo <user>

Check sudo permissions:
- sudo -l

Sudo configuration file:
- /etc/sudoers (edited with visudo to offer more security)

On Debian, sudo access is granted through membership in the sudo group.


### SSH :

Install:
- apt install openssh-server

Config:
- nano /etc/ssh/sshd_config
- nano /etc/ssh/ssh_config

Verif:
- service ssh status


### UFW :

Install:
- apt install ufw

Activate:
- ufw enable

Authorize a port:
- ufw allow <port>

Verif:
- ufw status
- service ufw status
- dpkg -s ufw

List rules with numbers:
- ufw status numbered

Delete a rule:
- ufw delete <X>


### LVM

Check partitions ans LVM usage:
- lsblk


### SUDO POLICIES :

Create or edit the sudo policy file:
- touch (or nano) /etc/sudoers.d/sudo_config

Create log directory:
- mkdir /var/log/sudo

Configuration directives:

	Defaults  passwd_tries=3
	Defaults  badpass_message="..."
	Defaults  logfile="/var/log/sudo/sudo_config"
	Defaults  log_input, log_output
	Defaults  iolog_dir="/var/log/sudo"
	Defaults  requiretty
	Defaults  secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"

Check sudo logs:
- ls /var/log/sudo
- cat /var/log/sudo/sudo_config


### PASSWORD POLICIES :

Edit the login.defs:
- nano /etc/login.defs

Install Password quality enforcement:
- apt install libpam-pwquality

Configure complexity rules in /etc/pam.d/common-password

	minlen=10 ucredit=-1 dcredit=-1 lcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root

_(explanations)_

	- minlen=10 ➤ The minimum characters a password must contain.

	- ucredit=-1 ➤ The password must contain at least one capital letter. The minus sign indicates a minimum required number of characters, while a plus sign would indicate a maximum.

	- dcredit=-1 ➤ The password must contain at least one digit.

	- lcredit=-1 ➤ The password must contain at least one lowercase letter.

	- maxrepeat=3 ➤ The password cannot have the same character repeated three consecutive times.

	- reject_username ➤ The password cannot contain the username within itself.

	- difok=7 ➤ The password must contain at least seven different characters from the last password used.

	- enforce_for_root ➤ We will implement this password policy for root.


### SCRIPT:

	#!/bin/bash

	arch=$(uname -a)
	cpuf=$(grep "physical id" /proc/cpuinfo | wc -l)
	cpuv=$(grep "processor" /proc/cpuinfo | wc -l)
	ram_total=$(free --mega | awk '$1 == "Mem:" {print $2}')
	ram_use=$(free --mega | awk '$1 == "Mem:" {print $3}')
	ram_percent=$(free --mega | awk '$1 == "Mem:" {printf("%.2f"), $3/$2*100}')
	disk_total=$(df -m | grep "/dev/" | grep -v "/boot" | awk '{disk_t += $2} END {printf ("%.1fGb"), disk_t/1024}')
	disk_use=$(df -m | grep "/dev/" | grep -v "/boot" | awk '{disk_u += $3} END {print disk_u}')
	disk_percent=$(df -m | grep "/dev/" | grep -v "/boot" | awk '{disk_u += $3} {disk_t+= $2} END {printf("%d"), disk_u/disk_t*100}')
	cpul=$(vmstat 1 2 | tail -1 | awk '{printf $15}')
	cpu_op=$(expr 100 - $cpul)
	cpu_fin=$(printf "%.1f" $cpu_op)
	lb=$(who -b | awk '$1 == "system" {print $3 " " $4}')
	lvmu=$(if [ $(lsblk | grep "lvm" | wc -l) -gt 0 ]; then echo yes; else echo no; fi)
	tcpc=$(ss -ta | grep ESTAB | wc -l)
	ulog=$(users | wc -w)
	ip=$(hostname -I)
	mac=$(ip link | grep "link/ether" | awk '{print $2}')
	cmnd=$(journalctl _COMM=sudo | grep COMMAND | wc -l)

	wall "	Architecture: $arch
	CPU physical: $cpuf
	vCPU: $cpuv
	Memory Usage: $ram_use/${ram_total}MB ($ram_percent%)
	Disk Usage: $disk_use/${disk_total} ($disk_percent%)
	CPU load: $cpu_fin%
	Last boot: $lb
	LVM use: $lvmu
	Connections TCP: $tcpc ESTABLISHED
	User log: $ulog
	Network: IP $ip ($mac)
	Sudo: $cmnd cmd"

Run the script:
- chmod +x script.sh
- ./script.sh


### CRONTAB:

Modify root's crontab:
- crontab -u root -e


### SIGNATURE:

Check the VM image checksum:
- shasum <machinename>.vdi

</details>

## 🧟   _Resources_

To complete this project, which differs significantly from other 42 curriculum projects, I had to learn many new concepts related to system administration, such as the kernel, the shell, disk partitioning, and firewall management.

Although I used common infrastructure choices (Debian, apt, etc.), it was still necessary to research and understand the advantages and disadvantages of each solution.

Numerous online resources are available to help understand the subject more clearly and divide it into smaller, more approachable topics:
- https://noreply.gitbook.io/born2beroot
- https://42-cursus.gitbook.io/guide/1-rank-01/born2beroot

Questions regarding the specific advantages and disadvantages of each configuration or tool chosen for the project are frequently discussed on various forums :
- https://blog.microlinux.fr/choix-linux/
- https://www.peerspot.com/products/comparisons/debian_vs_rocky-linux
- https://blog.packagecloud.io/know-the-difference-between-apt-and-aptitude/
- https://www.reddit.com/r/debian/comments/9whj01/whats_the_difference_between_apt_aptitude_aptget/?tl=fr _(scroll until you got djbon2112 explanations 11/15/2018)_
- https://tuxcare.com/fr/blog/selinux-vs-apparmor/
- https://www.reddit.com/r/CentOS/comments/102ma38/apparmor_vs_selinux_quick_comparision_with_top_10/?tl=fr

Finally, IA (ChatGPT) was used as a language support tool to improve clarity and help refine this documentation.


<details>

<summary> 🛠️ _Project Description_</summary>

#### Debian VS Rocky Linux

Debian was chosen for its stability, long-term support, and large community.
It is a non-profit distribution, which aligns with the open-source philosophy of Linux.
Rocky Linux is more enterprise-oriented, while Debian is well suited for learning system administration fundamentals.

#### VirtualBox VS UTM

VirtualBox was chosen because it is officially supported and recommended by 42.
It offers full compatibility with Debian, advanced networking features, and predictable behavior across different host systems.
UTM is more adapted to Apple Silicon Macs but provides less standardization for this project.

#### UFW VS Firewalld

UFW was chosen because it is simpler to configure and well integrated with Debian.
It provides clear and readable commands, making it more accessible for beginners, while still being efficient for basic firewall configuration.

#### AppArmor VS SELinux

AppArmor is enabled by default on Debian, which is why it was used in this project.
SELinux is more complex and commonly used in enterprise distributions such as Rocky Linux.
AppArmor provides sufficient security for this project while remaining easier to understand and manage.

#### apt VS aptitude

apt is a modern and simplified package manager recommended for daily use on Debian systems.
aptitude offers more advanced dependency management and was historically used before apt, but it requires more user interaction and decision-making when resolving dependencies.

</details>
