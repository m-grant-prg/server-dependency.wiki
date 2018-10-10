# Dependency On Server At Boot

--------
Contents
========

1 ... Project Description

2 ... AutoTools (configure and make) Installation

3 ... Ubuntu Installation

4 ... Debian and Raspbian Installation



-------------------------
1 ... Project Description
=========================

This project enables you to test whether a server is contactable during boot and
execute a series of commands depending on the outcome. It is probably easiest to
understand from an example.

The Problem
-----------
You have a laptop which when you are in the office needs to automatically mount
some shares from an internal server. When travelling you don't want the laptop
to attempt to automount the shares because that produces boot errors and boot
delays. So a plain auto entry in /etc/fstab is out.

The Solution
------------
Install this project.
Enter the shares in /etc/fstab with the noauto option.
Add the server to the /etc/dosab/server.list file.
Add the mount commands to a file you create called
/etc/dosab/server-name.available. (In this case if the server is unavailable you
just want to do nothing so there is no server-name.unavailable file.

Now, every time you boot the laptop it will mount the shares if the server is
available and otherwise do nothing.

Actual example files are available in the source tree in src/conf/etc and
installed by the project in $docdir (often /usr/share/doc/server-dependency or
/usr/local/share/doc/server-dependency).


-------------------------------------------------
2 ... AutoTools (configure and make) Installation
=================================================

a) ... Download either the source or distribution tarball (the .tar.gz file)
	from:-
	https://github.com/m-grant-prg/server-dependency/releases

b) ... Extract the tarball preserving the directory structure.

c) ... cd to the directory created.

d) ... If you downloaded the source tarball type 'autoreconf -if'

e) ... Type './configure --enable-systemd=yes'

f) ... As root or sudo, type 'make install clean'

g) ... Edit the server.list file to enter the servers to check.

h) ... Create server-name.available and server-name.unavailable files as
	required.

(Quote marks are for textual clarity only).

To uninstall the package:

1 ... cd to the directory created in the above install process.

2 ... As root or sudo, type 'make uninstall clean'


-------------------------
3 ... Ubuntu Installation
=========================
This script is available as an Ubuntu package hosted in a Personal Package
Archive (PPA). If you add this PPA to your software sources then you can easily
install, update and remove the package.

To view the details of this PPA please follow the link below:-
* 	https://code.launchpad.net/~m-grant-prg/+archive/ubuntu/utils


To add this PPA to your system please type the following:-
* 	sudo apt-get install software-properties-common
* 	sudo add-apt-repository ppa:m-grant-prg/utils
*  	sudo apt-get update

To install this script on your system for use please type the following:-
*  	sudo apt-get update
*  	sudo apt-get install server-dependency
*  	After installation please follow section "2 ... AutoTools (configure
 	and make) Installation" from item (g) onwards.

To uninstall this package at any time please type:-
	sudo apt-get remove server-dependency


--------------------------------------
4 ... Debian and Raspbian Installation
======================================
Debian and Raspbian packages can be installed from a repository hosted at Bintray:-

To add this repository to your system please type the following:-
* 	sudo apt-get install software-properties-common apt-transport-https
* 	sudo add-apt-repository 'deb https://dl.bintray.com/mggrantprg/utils stretch stable'
*  	sudo wget -qO - https://bintray.com/user/downloadSubjectPublicKey?username=mgrantprg | sudo apt-key add -
*  	sudo apt-get update

To install this script on your system for use please type the following:-
*  	sudo apt-get update
*  	sudo apt-get install server-dependency
*  	After installation please follow section "2 ... AutoTools (configure
 	and make) Installation" from item (g) onwards.

To uninstall this package at any time please type:-
	sudo apt-get remove server-dependency
