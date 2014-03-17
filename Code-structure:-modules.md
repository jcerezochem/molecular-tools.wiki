The present project is mainly intended to provide a set of "standard" routines to manipulate chemical information, therefore the /src/modules folder can be considered the core of the project. The different tools are "simply" and application of the introduced paradigm.

The modules folder includes a f90 file for each module. The organization of the subroutines in the different modules has been done in terms of the similarity of the operations performed. For instance, gro_manage performs basic operations on gromacs structure (gro) and topology (top, itp) files; while gaussian_manage parses information from gaussian log files.

There are some basic level modules, that are required for most of the other modules. This modules are not dependent on any other module. They are:

* structure_types: it does not contain subroutines, but the new data types used throughout. It is probably the most important building module, as it sets how the information will be stored, accessed and passed to subroutines. It defines the pseudo-objects of our chemical world, such as atom (with attributes such as mass, charge, x, y, z...), resmol (residue or molecule with atoms, name...)
* alert_msg: support for "notes" and "fatal" errors, to be called in the program
* constants: some constants and conversion factors
* matrix_mod: a module with basic (diagonal) matrix manipulations, including diagonalization, and matrix/vector reordering.

The second level modules perform specialized operations, mainly using the data types, constants and conversion factors and matrix subroutines defined in the low level modules. They are:


Please note that such modules are in constant development and you might encounter serious bugs!
