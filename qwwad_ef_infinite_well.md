The **qwwad_ef_infinite_well** program calculates the eigenstates in an infinite quantum well analytically, as described in "Quantum wells, wires and dots" (4th ed., section 2.1).

Input files
====
(None needed)

Output files
====
```bash
E*.r    # Energies of states
        # Column 1: state index
        # Column 2: energy [meV]

wf_*i.r # Wavefunction of state i
        # Column 1: position [m]
        # Column 2: amplitude [m^{-0.5}]
```

In each case, the '*' is replaced by 'e', 'l' or 'h' for electrons, light-holes or heavy-holes respectively.

Options
====
```bash
 -L [ --wellwidth ] arg (=100)
        Width of quantum well [angstrom].

 -m [ --mass ] arg (=0.067)
        Effective mass (relative to free electron).

 -N [ --nz ] arg (=100)
        Number of spatial points for output file.

 -s [ --nst ] arg (=1)
        Number of states to find.

 -p [ --particle ] arg (=e)
        ID of particle to be used: 'e', 'h' or 'l', for
        electrons, heavy holes or light holes respectively.

 --vcb arg (=0)
        Band-edge potential [eV]

 --alpha arg (=0)
        Non-parabolicity parameter [eV^{-1}]

 --barrierwidth arg (=0)
        Width of barriers [angstrom]
```

Examples
====
Compute the ground state in a 150-angstrom well with effective mass = 0.1 m0:

```bash
qwwad_ef_infinite_well --wellwidth 150 --mass 0.1
```

Compute the first three heavy-hole states in a 200-angstrom well, using effective mass = 0.62 m0:

```bash
qwwad_ef_infinite_well --wellwidth 200 --mass 0.62 --particle h
```

Compute the ground state in a 100-angstrom well and "pad" the computed wave functions with 100-angstrom barriers:

```bash
qwwad_ef_infinite_well --wellwidth 100 --barrierwidth 100
```