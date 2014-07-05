The present project is mainly intended to provide a set of "standard" routines to manipulate chemical information. Therefore the /src/modules folder, where the modules containing such subroutines are placed, can be considered the core of the project. The different tools are "simply" and application of the proposed paradigm.

The modules folder includes a f90 file for each module. The organization of the subroutines in the different modules has been done in terms of the similarity of the operations performed. For instance, gro_manage performs basic operations on Gromacs structure (gro) and topology (top, itp) files; while gaussian_manage parses information from Gaussian log files.

There are some basic level modules, that are required by most of the other modules. This modules are not dependent on any other module. They are:

* `structure_types`: it does not contain subroutines, but the new data types used throughout. It is probably the most important building module, as it sets how the information will be stored, accessed and passed to subroutines. It defines the pseudo-objects of our chemical world, such as atom (with attributes such as mass, charge, x, y, z...), resmol (residue or molecule with atoms, name...)
* `alerts`: support for messages (such as "notes" and "fatal" errors) to be called in the main program
* `constants`: some constants and conversion factors
* `matrix_mod`: a module with basic (diagonal) matrix manipulations, including diagonalization, and matrix/vector reordering. A diagonalization version relying on the lapack library is also included.
* `line_preprocess`: subroutines to manage long characters (lines), such as splitting the line.

The second level modules perform specialized operations, mainly using the data types, constants and conversion factors and matrix subroutines defined in the low level modules. They are:

* `atomic_geom`: basic geometric measurements of atomic systems: bond lengths and valence/dihedral angles
* `ff_build`: subroutines useful when building a Force Field, such as atom type guessing or bonded information generation
* `molecular_structure`: routines related to the management of the molecular structure, such as obtaining the connectivity pattern or set masses and atom elements
* `gro_manage`: write/read gro files and gromacs topology files (top and itp)
* `pdb_manage`: write/read pdb files (including CONNECT lines)
* `xyz_manage`: write/read xyz files (includes gaussian .com generation)
* `gaussian_manage`: parse gaussian log files
* `gaussian_manage_notypes`: parse gaussian log files (version not depending on structure_types)
* `gaussian_fchk_manage`: parse gaussian log files (most routines do not use structure_types)
* `molcas_UnSym_manage`: parse molcas UnSym files (still under development)
* `molpro_manage`: parse Molpro output files (limited functionality)
* `internal_module`: subroutines dealing with internal coordintes including Wilson matrix manipulation and GF method solver.
* `zmat_manage`: some basic manipulations dealing with Cartesian to Z-matrix transformations. 
* `symmetry_mod`: subroutines to detect symmetry and identify equivalent atoms
* `symmetry_mod_notypes`: subroutines to detect symmetry and identify equivalent atoms (version not depending on structure_types)
* `allocation`: routines dealing with allocating atoms/molecule information (deprecated, needs a specific structure_types module that is not supported currently)

Please note that such modules are in constant development and you might encounter some bugs!

[NEXT: Code structure: tools](https://github.com/jcerezochem/molecular-tools/wiki/Code-structure:-tools)