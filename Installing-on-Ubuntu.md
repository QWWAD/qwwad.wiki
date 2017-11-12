**Ubuntu** is a free Linux-based operating system, which combines ease-of-use with access to a vast library of free-software through its Software Centre.  We provide a simple, automated installation procedure for Ubuntu users, and we strongly recommend it as the best operating system for running QWWAD.

Installation instructions
====
Our public package archive is available at https://launchpad.net/~qwwad-dev/+archive/release

Add it to your list of software repositories by typing the following in a terminal:

~~~~
::sh
sudo apt-add-repository ppa:qwwad-dev/release
~~~~

Press Enter when prompted, to complete the process.

Now update your list of software and install QWWAD:

~~~~
::sh
sudo apt-get update
sudo apt-get install qwwad
~~~~

That's all!

The QWWAD software will be updated automatically whenever you update your system.


What if I don't have Ubuntu?
====
Naturally, many people don't use Ubuntu as their operating system.  If that applies to you, our strong recommendation is to install QWWAD in an Ubuntu virtual machine (VM).  It's really much easier than installing QWWAD and its dependencies from scratch!

One good (and free!) option for a VM is [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads), which is available for Windows, Mac, Linux and Solaris.

* After installing VirtualBox, grab your [free copy of Ubuntu Desktop](http://www.ubuntu.com/download).
* Start up VirtualBox and hit the "New" button.  Use the "Create Virtual Machine" wizard that pops up to install your copy of Ubuntu Desktop.
* After installation, start Ubuntu and open up a terminal window (CTRL+ALT+T).
* Install some useful development headers:

~~~~~~
sudo apt-get install dkms linux-headers-generic
~~~~~~

* Now in the VirtualBox menu, choose: Devices->Insert Guest Additions CD Image... option.  An automated installer should start inside your Ubuntu VM.  Follow the instructions, and restart Ubuntu after it has finished
* You can now use the simple automated QWWAD installer as described at the top of this page!

Windows 10
====
Recent versions of Windows 10 offer a much better way to interoperate with Ubuntu.  You can enable the Windows Subsystem for Linux as described in [this guide](https://msdn.microsoft.com/en-gb/commandline/wsl/install_guide?f=255&MSPPError=-2147217396).  This will give you a fully-functional Ubuntu shell within Windows itself!  You can then simply follow the instructions at the top of this page to install QWWAD.