We recommend that you [[install QWWAD in Ubuntu|Installing on Ubuntu]], since it's much easier, all software dependencies are installed automatically and it will automatically keep your software updated.  If, however, you're using a different operating system, this will probably be your preferred option.

The following sections describe a fairly general set of steps for building and installing QWWAD.  There are also some [additional notes](ARC installation) that probably only apply to users of the ARC supercomputer at the University of Leeds.

Download the package
====
Create a folder for building your copy of QWWAD.  I normally do this in a folder called "devel" in my home folder, but you can choose whatever you like.

```bash
mkdir -p ~/devel
cd ~/devel
```

Download the latest version of the QWWAD package from https://launchpad.net/qwwad into the folder you just created. At the time of writing, the latest package is called "qwwad-1.5.2.tar.gz", but the number in the filename will always be the version of QWWAD you're using.  You'll need to use the appropriate filename in the instructions below!

You can automatically download the file from the command-line by typing:

```bash
wget https://launchpad.net/qwwad/1.5.x/1.5.2/+download/qwwad-1.5.2.tar.gz
```

Now unpack the package by typing:

```bash
tar -xzf qwwad-1.5.2.tar.gz
```

This will have created a new subfolder called "qwwad-1.5.2" that contains all the source code for QWWAD.  Go into that folder and create a separate workspace to build the package:

```bash
cd qwwad-1.5.2
mkdir -p ../qwwad-1.5.2-build
```

Install dependencies
====
QWWAD depends on a few free software libraries, which you will need to install on your system.  They are available on all commonly-used versions of Linux; take a look in your software centre or package manager.  Just make sure you get hold of the *development files* for the library... these packages normally have "-dev" or "-devel" on the end of their names.  The current list of libraries is as follows:

* **armadillo** - for linear algebra
* **boost-program-options** - for processing command-line arguments
* **gfortran** - for interfacing with the linear algebra libraries
* **GNU Scientific library (GSL)** - for a range of mathematical tools, including root-finding, special functions etc
* **Help2Man** - for generating documentation
* **LAPACK** - for low-level linear algebra tasks
* **libXML++** - for reading the material library

Dependencies in Ubuntu
----

If you're using Ubuntu, and you have added our package repository, then you can get hold of all these dependencies automatically using:

```bash
sudo apt-get build-dep qwwad
```

If you're not using the repository, and you just downloaded a package, you can get hold of the dependencies using:

```bash
sudo apt-get install gfortran help2man libarmadillo-dev libboost-program-options-dev libgsl0-dev liblapacke-dev liblapack-dev libxml++2.6-dev
```

Dependencies in Mac OS X
----

Mac users first need to install a few development tools:

* **Xcode** - install from the Mac App Store, this gives the GNU C compiler
* **MacPorts** - install from [MacPorts](http://www.macports.org), this gives access to many libraries and useful tools
* **gfortran** - search for "gfortran" and your flavour of Mac OS X, i.e. "Yosemite" for the binaries, follow the instructions to install the fortran compiler

Finally, the remaining dependencies can be obtained from MacPorts by typing the following in a terminal:

```bash
sudo port install gsl boost armadillo lapack blas
```

Dependencies in Windows
----
Working as a developer on Windows can be much more challenging than on Linux.  You may wish to install Ubuntu in a Virtual Machine, and work from there instead.  The following "guide" offers some suggestions that may be useful if you do decide to try developing QWWAD in Windows.

You can try installing QWWAD inside an [MSYS2 terminal](http://www.msys2.org/).  I haven't (yet) managed to get QWWAD working with the Visual Studio compiler, so the instructions below make use of the GNU GCC compiler instead.

To install the dependencies for MSYS2 builds using a mingw64 terminal, use:

```bash
ARCH=mingw-w64-x86_64 # Assuming you're in a 64-bit shell
pacman -S --needed --noconfirm \
          git             \
          base-devel      \
          $ARCH-cmake     \
          $ARCH-gcc       \
          $ARCH-ninja     \
          $ARCH-armadillo \
          $ARCH-boost     \
          $ARCH-gsl       \
          $ARCH-lapack    \
          $ARCH-libxml++2.6
```

Configure the build
====
After installing all the dependencies, you can now configure your workspace ready for building QWWAD:

```bash
cd ~/devel/qwwad-1.5.2-build
../qwwad-1.5.2/configure
```

Newer versions of QWWAD use the "CMake" build system, so instead of the above, you should run:
```bash
cd ~/devel/qwwad-1.6.0-build
cmake ../qwwad-1.6.0/
```

If you are working in MSYS (for Windows builds), then you need:
```bash
cd ~/devel/qwwad-1.6.0-build
cmake -G "MSYS Makefiles" ../qwwad-1.6.0/
```

This will check that your system has all the required libraries and set up the build, using default options.  It will set the installation directory for QWWAD to a sensible default location.  On Ubuntu, this is "/usr/local/".  However, you can choose a different installation directory by using the --prefix configuration option.  For example, to set your installation folder to "/opt/", you can do:

```bash
../qwwad-1.5.2/configure --prefix opt/
```

Build QWWAD
====
To compile and link the software, simply type:

```bash
make
```

On modern machines, you can use the -j option to build on multiple processes at once, which can speed things up.  For example, to build in 4 simultaneous processes:

```bash
make -j4
```

Install QWWAD
====
Finally, after the programs have finished building, you can install everything to your specified installation directory using:

```bash
make install
```

If you chose to install it in a system folder rather than your home folder, you'll need to have root access to your machine:

```bash
sudo make install
```

Don't panic!
====
If you run into difficulty, you can ask for help on our [answers page](https://answers.launchpad.net/qwwad).  If you think you've found a bug, then please report it in the [bug tracker](https://bugs.launchpad.net/qwwad)