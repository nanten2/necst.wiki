# Purpose
- This page introduces a process of setting up the NECST Server in order to develop NECST and to examine the controll system.
- If necessary, you select different choices.

# Summary
Install　the following items.
- Ubuntu 18.04 LTS
- anaconda3-4.4.0 (python 3.6.1)
- ROS (melodic)

# Procedure
## 1. Obtain the install media
- Access to [the Ubuntu official page](https://www.ubuntu.com/) and get the ISO file.
  - version : 18.04 LTS
  - type : Server

## 2. Install the OS
- Connect a DVD drive and boot up from the media.
  - If it boot EFI Shell :  exit[enter]
- Select menu of what you boot. 
  - Select "Install Ubuntu Server" 
- Select a Language : 
  - Select "English - English"
- Select your location : 
  - Select "United States"
- Configure the keyboard
  - Detect keyboard layout?  --  Select "no"
  - Select "Japanese - Japanese"
- Configure the network :
  - Hostname -- input "necst" (If necessary, please input optional name.) 
- Set up users and passwords :
  - Full name -- necst
  - Username -- necst
  - password -- optional password
- Encript your home directory?  -- "no"
- Configure the clock :
  - Time zone -- (default)
- Partition disks :
  - method -- "Guided - use entire disk and set up LVM"
- install UEFI ？ -- yes
- write the changes to disks?  -- yes
- wait for a little time until installation starts. 
- Configure the package manager :
  - HTTP proxy  --  (blank)
- Configureing tasksel :
  - Select "No automatic updates"
- Software selection : 
  - Select "Manual package selection" 
- Finish installation and reboot automatically.


## 3. environment set up
log in (input password)

### 3.0 get the setup script
- `mkdir ~/git`
- `git clone https://github.com/nanten2/necst.git ~/git/necst`

run setup script in the order of the steps written hereafter
- `cd ~/git/necst/setup_scripts`

### 3.1 set up the repository and apply updating.
`bash 01_add_jp-rep_and_upgrade.sh`
- check for update/upgrade 
  - `sudo apt-get update`  (checking that URL is ftp.jaist.ac.jp )
  - `sudo apt-get upgrade`  (finish instantly)

### 3.2 install the SSH server and text editor
`bash 02_install_ssh_and_editor.sh`
- check if the SSH server started :: `ssh localhost`

### 3.3 set up timer
`bash 03_set_timezone_utc_and_install_ntp.sh`
- check the time set to be UTC :: `timedatectl`
- check if the NTP server is accessible :: `ntpq -p`

### 3.4 install python related packages
`bash 04_install_python.sh`

### 3.5 install the ROS package
`bash 05_install_ros_melodic.sh`

### 3.6 install GUI
`bash 06_install_gui.sh`
- input login-password of VNC

### 3.7 Other setting

### 3.7.1 set up the IP address
- check the default setting  :: `ip a`
  - [example](https://gist.github.com/ars096/eacf1b925c9e4d3aeb6d29243adfdd2b#file-gistfile1-txt)
 (interface name : enp0s31f6)
- set up the IP address 
  - edit in /etc/network/interfaces :: `sudo emacs /etc/network/interfaces`
  - reference: [~/git/necst/config/etc-network-interfaces.nagoya](https://github.com/nanten2/necst/blob/master/config/etc-network-interfaces.nagoya) 
  - attention : interfce name is comformed to the name examined by `ip a` 
- apply the setting by rebooting PC
  - `sudo reboot`

### 3.7.2 add user
make the user "amigos" 
- `sudo adduser amigos`
  - input password

## 4. install NECST package
log in as amigos 

### 4.0 obtain the setup script
- `mkdir ~/git`
- `git clone https://github.com/nanten2/necst.git ~/git/necst`

run the setup script in the order of steps written hereafter
- `cd ~/git/necst/setup_scripts`

### 4.1 set up the amigos account
`bash 11_setup_account_melodic.sh`
- set up VNC

### 4.2 install python / anaconda
`bash 12_install_anaconda.sh`


### 4.3 set up the NECST package
- lead the path 
`source ~/.bashrc`
- set up the 
`bash 13_setup_necst.sh`
- lead the path again
`source ~/.bashrc`

### 4.4 run the NECST
- terminal 1 : 
  - `roscore`
- terminal 2 :
  - ipython
  - $`import ROS_controller`
  - $`con = ROS_controller.controller()`

### 4.5 set up the ROS monitor
`bash 14_setup_monitor.sh`

