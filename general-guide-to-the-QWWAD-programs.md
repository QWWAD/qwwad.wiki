QWWAD provides a set of programs, each of which is designed to solve a single self-contained problem in quantum electronics.  You can find information about the specific programs in the [[QWWAD program index]].  This page describes the common behaviour that is shared by all the programs... we hope that once you're familiar with one program, the rest should be easy to learn.

General overview (an example)
======
This section gives you a very quick overview example of how to run a program from QWWAD.  The example uses the "[[qwwad_ef_infinite_well]]" program, which solves the Schroedinger equation for an infinite quantum well.

QWWAD programs are all (to date) run from the command-line within a terminal.  You can open a terminal quickly in Ubuntu by pressing CTRL+ALT+T.  Each program is run by typing its name, followed by a number of optional arguments.  For example,

```bash
qwwad_ef_infinite_well --width 10 --mass 0.067 --states 3
```

The command above runs qwwad_ef_infinite_well, and specifies a width of 10 angstrom and an effective mass of 0.067m_0 for the quantum well, and tells the program to find the first three states in the well.  You can specify as many or few options as you like.  If you miss one out, a "sensible" default value will be used (for example, the width is set to 100 angstrom).

The programs are designed to be "quiet" while they run... in that they **do not print any information to the screen unless they experience an error**.

The output of the program is given in ***output files***, which are created in the working directory.  In this case, we find four files in the folder:

```bash
Ee.r     # List of energies for each state
wf_e1.r  # Wave function for state |1>
wf_e2.r  # Wave function for state |2>
wf_e3.r  # Wave function for state |3>
```

Output files are always designed to human readable.  For example, Ee.r contains a simple list of values (the number of the state, followed by its energy in meV):

```bash
# Ee.r
# ------
1	5.61239010808272269e+03
2	2.24495604323308908e+04
3	5.05115109727445160e+04
```

The wf_e1.r file contains the spatial location (in metres) followed by the wavefunction amplitude (in 1/sqrt(m)) at each point in the structure.

```bash
# wf_e1.r
# -------
0.00000000000000000e+00	0.00000000000000000e+00
1.01010101010101015e-11	1.41891632174543884e+03
2.02020202020202030e-11	2.83640391503126648e+03
3.03030303030303077e-11	4.25103549000632393e+03
4.04040404040404059e-11	5.66138663258778979e+03
5.05050505050505041e-11	7.06603723872543924e+03
6.06060606060606153e-11	8.46357294432601884e+03
...
```

This file can be plotted simply using any plotting software.  I like XmGrace, but you can use whatever you like!

[[img src="wf_e1.png" width="350" alt="Wavefunction for lowest state in an infinite quantum well"]]

Finding help
======
Clearly, a quantum mechanical simulation tool will always require some investment of time and effort from the user in order to see its full potential!  We've tried to offer as much useful documentation as possible, but the best way to learn is to experiment!  This section describes where to find useful information about each of the QWWAD programs.

The text book
------
The physical models that the QWWAD software solves often require a great deal of explanation, which is far beyond the scope of a simple online help page.  We strongly recommend that you read our textbook, which gives detailed explanations of the theory and many useful examples:

  P. Harrison and A. Valavanis, "Quantum Wells, Wires and Dots", (4th Edition),  Wiley, Chichester (2016).

The forthcoming 4th edition of the book also provides a large number of end-of-chapter example questions, which will provide a useful set of exercises for new users of the software.

Earlier editions of the textbook are already available from all good technical bookshops and still provide full descriptions of most of the theoretical methods used by the QWWAD software.

Command-line help
------
All the programs in QWWAD provide their own quick command-line help information.  This is really designed as a quick reference for experienced users of the program, but new users can find valuable information here too.  Simply type "--help" after the name of the program.  For example:

```bash
qwwad_ef_infinite_well --help
```

Manual pages
------
Each program is accompanied by a manual page, which can be accessed by typing "man" followed by the name of the program.  In many cases, this gives the same information as the "--help" option.

```bash
man qwwad_ef_infinite_well
```

Bug reports
------
QWWAD is new software, so you can expect to find many teething problems!  Please help us to fix things by reporting any bugs you find to https://bugs.launchpad.net/qwwad/

Input and output files
======
As described above, QWWAD programs always use human-readable (ASCII) text files to store all input and output data.  Some programs, such as "qwwad_ef_infinite_well" don't require any input files, since they only need simple information (well width etc) to perform their calculations.  Other programs need to read data (e.g., potential profiles) from one or more input file.  Please see the [[QWWAD program index]] for the specific requirements of each program.

One of our aims is to make the QWWAD "building block" programs fit together easily.  To assist this aim, we have chosen a set of [[default file names]] which share the same meaning between all the programs.

Option handling
======
All QWWAD programs accept a number of options, which allow their behaviour to be customised.  Arguments can be provided either as command-line arguments, in configuration files or as system environment variables.  The "--help" option can be used with any program to see all the other available options.  For example, here's part of the "--help" information the "qwwad_ef_infinite_well" program:

```bash
Program-specific options:
  -L [ --width ] arg (=100)  Width of quantum well [angstrom].
  -m [ --mass ] arg (=0.067) Effective mass (relative to free electron).
  -N [ --nz ] arg (=100)     Number of spatial points for output file.
```

Command-line arguments
------
All command-line arguments are specified after the name of the program.  You can use a long form of the argument (e.g., "--width"), which starts with two hyphens.  For example,

```bash
qwwad_ef_infinite_well --width 200
```

Some options have an equivalent short form (e.g., "-L") that starts with one hyphen.  For example,

```bash
qwwad_ef_infinite_well -L 200
```

Use either form; it's just a matter of personal preference!  In the [Example Scripts], we generally use the long form, because it's a bit easier for new users to see what's going on.

If you do not specify an option, then its default value will be used.  You can see the default options in parentheses (=whatever) after the name of the option in the --help info.

All of the programs also accept a few special options:

```bash
qwwad_ef_infinite_well --config  # Specify the name of the configuration file (see section below)
qwwad_ef_infinite_well --help    # Display help information!
qwwad_ef_infinite_well --verbose # Print extra information to screen when the program runs
qwwad_ef_infinite_well --version # Display the current version of QWWAD
```

A set of commonly-understood options is documented at the [common options] page.

Configuration files
------
If you wish to override some of the default options, you can create a configuration file to hold your preferred values.  This might be useful if, for example, you plan to work mostly with a different material system (our code always defaults to GaAs/AlGaAs).  For example, let's say we wanted to make QWWAD use CdTe as its default material.  We would then want to set the default mass option for to 0.11 instead of 0.067.

To achieve this, create a configuration file.  It can have any name, but QWWAD will automatically look for a file called "qwwad.cfg" in the current directory.  The file then simply contains "name=value" pairs for each option we wish to set, for example:

```cfg
mass=0.11
potential=200
```

This file specifies the default effective mass and potential for use with QWWAD.  You can still override the values from the configuration file by using command-line arguments, as described in the previous section.

You can create a range of different configuration files with different names, to handle a range of different setups for your simulations (e.g., one for simulating CdTe/CdMnTe, one for SiGe etc).  You just need to tell the QWWAD programs which file you wish to use by saying something like:

```bash
qwwad_ef_infinite_well --config GaN.cfg
```

Environment variables
------
Finally, you can also set system-wide default values for QWWAD programs by setting environment variables.  You need to put the option names in uppercase and prefix them with "QWWAD_".  For example, you can set the default values for mass and potential by typing the following into a terminal:

```bash
export QWWAD_MASS=0.11
export QWWAD_POTENTIAL=200
```

Take care, because this will affect **all** QWWAD programs run within that terminal session, regardless of which directory is used!  These environment variables can, however, be overridden by the values in a configuration file, which in turn are overridden by command-line arguments.

If you wish to set QWWAD environment variables automatically when you open **any** terminal session, you can add them to the end of you "~/.bashrc" file.  Again, use this approach with great care, because it will override the default behaviour for all QWWAD programmes run on your system.