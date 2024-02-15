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

## Setup without blescan-backend

TODO finish this part.

- Clone the repository manually:  
`$ git clone https://github.com/Crowd-Management-Japan/blescan`
- move into the folder with `$ cd blescan` and run  
`$ ./etc/install.sh`  