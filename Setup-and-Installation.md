The short description of the setup is already in the main readme file.
This page is meant as a detailed step by step explanation for not that experienced users.  
Code blocks starting with `$` are commands for the command line (without typing the actual `$`).

In general this software is meant to be used with multiple raspberries running and measuring at the same time.
Every device can have its own `id`. The `id` is stored together with the data. This allows to concat all files together at a later point for easier analysis.
You can choose the (integer) ids however you like, but an easy way is just enumerating devices.
If you have 50 devices you use `id`s 1 to 50.  
As this `id` differs from device to device, this site uses `<id>` as a placeholder for the corresponding `ìd` of the raspberry that you are working on.

## Dependencies

To use the blescan-software like described in this manual you need to have the following packages installed:
- git
- python3
- python3-venv

## Preface

It is suggest to run blescan on a freshly installed Raspberry Pi to avoid issue with packages dependencies and conflicts with existing software. It has been tested successfully on Raspberry 3B, 4B, and Zero, although it will likely work on newer hardware too. However, there are known issue with the latest Raspbian OSs, so it is recommended to use slightly old distributions. It has been tested on the bookworm distribution (image file available [here](https://downloads.raspberrypi.com/raspios_lite_armhf/images/raspios_lite_armhf-2024-03-13/2024-03-12-raspios-bookworm-armhf-lite.img.xz)). On newer distribution of the Raspbian OS there could be issues related to the dependencies of the bluepy library with the latest Python edition.

## Setup using blescan-backend

First, install and run the backend. For detailed information, have a look at the readme and wiki of the [blescan-backend](https://github.com/Crowd-Management-Japan/blescan-backend) project.  
Let `<url>` be the server-url consisting of the ip address and port of the running system (e.g. '192.168.1.100:5000'). 
Here you have to put in your value.

- Download the installation script  
The backend has an access point for downloading the installation script.  
With `$ curl <url>/setup/install_<id> > install.sh` you download the script from the server and save it into the file named `install.sh`.  
This script will install blescan in your working directory (including cloning the git repository and setting up a connection to the backend).  
You can edit the specific contents of the script by changing the corresponding file on your server. 

- Make the file executable  
run `$ chmod +x install.sh`

- Execute the script  
run `$ ./install.sh`

The default installation script from the backend will first run the local installation script and in a second step connect blescan to the server.

## Setup without blescan-backend

- Clone the repository manually:  
`$ git clone https://github.com/Crowd-Management-Japan/blescan`

- move into the folder with `$ cd blescan` 

- make the file executable by running
`$ chmod +x etc/install_local.sh`

-  Execute the installation script  
`$ ./etc/install_local.sh`  

After this script has finished the installation is done.  
Blescan will now run without any connection to a backend. 
The only configuration file that is inspected is in `blescan/config.ini`.
You can edit it manually.
To run blescan either just reboot the device or execute the command
`$ sudo systemctl restart blescan.service`.

Note: depending on the packages already installed when blescan is being installed and the system condition you may have to confirm yes once during the installation. Just press `Y` and `enter`.


If interested, here is a small explanation what is happening in the installation script:
- The user is added to the usergroup `bluetooth`. This is necessary to use the bluetooth functionality without using sudo 
- python environment: 
Use python-venv to install a virtual environment. 
This means that all installed packages are installed at an isolated place. 
You can activate the environment with `$ source .venv/bin/activate` and deactivate with `$ deactivate`.  
After creating the environment, all dependencies are installed.  
- systemd service:  
This will add the `etc/start.sh` script to autostart, which means that it is run when rebooting the device.  
Afterwards a crontab to reboot every night at 1 am is added.
- In the end the `etc/install_wrapper.py` is executed, which finishes the installation.