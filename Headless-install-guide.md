This is a short guide on how to install Hemis from the command line on most Linux distributions.

=== VPS ===

We made a simple script that will install and launch Hemis on a standard (Ubuntu) linux VPS. 

It can be found here: https://raw.githubusercontent.com/Hemis-Blockchain/Hemis/main/vps-install.sh

The script assumes you are running as root on a clean (Ubuntu) VPS. To install Hemis, run the following command:

``wget https://raw.githubusercontent.com/Hemis-Blockchain/Hemis/main/vps-install.sh && bash vps-install.sh``

=== Raspberry PI / Other distributions ===

If you are not installing as root on a clean (Ubuntu) VPS. The script will not work and you will need to install manually.

First, determine what version of Hemis you need. For most distributions, `Hemis-Linux.zip` will work fine. For a 32bit Raspberry PI you will need 
Hemis-Arm32.zip. For a 64bit Raspberry PI you'll need Hemis-AArch.zip 