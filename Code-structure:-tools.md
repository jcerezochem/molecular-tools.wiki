The subroutines included in the previously described [modules](https://github.com/jcerezochem/molecular-tools/wiki/Code-structure:-modules) are intended to facilitate the development of basic tools to manipulate/analyse chemical data from structure files or chemical software output. In this project, we include some basic tools that can be used as an example and, in some cases can be of some help to perform same basic manipulations from command line.

The tools are divided in different folders along /src as function of the topic they cover. Concretely, the following folders are included:

`src/normal_modes/`: tools to generate normal mode animation files and scans
* `nm_cartesian`: reads the vibrational analysis from a gaussian log or fchk are uses that information to generate the animation plots and the input scans for gaussian along the normal modes. If you have [vmd](http://www.ks.uiuc.edu/Research/vmd/) installed, you can view the animations with it.
* `nm_internal`: reads the Hessian and gradient from a gaussian log or fchk and perform a vibrational analysis in internal coordinates following the recipes by Wilson-Decius-Cross. Note that only sets of internal coordinates arising from a Z-matrix are allowed. If you have [vmd](http://www.ks.uiuc.edu/Research/vmd/) installed, you can view the animations with it.

`src/bonded_info/`: compute bonds&angles from structure files
* `calc_RMSD_bonded`: compute all bond length, valence angles and dihedral defined along bonded connections and, for each class, computed the RMSD between a two structures (pdb, gro, log, fchk).
* `geom_param_list`: given a structure file (pdb, gro, log, fchk) list of parameters defined with atom labels, it computes the values for such internal coordinates. It is useful to compare the structures arising for the same molecule using, e.g. different optimization methods. The list is written to a file whose first line is the number of parameters to evaluate and then the parameters given as comma-separated atom labels.

`src/build_top/`: a topology generator
* `build_top`: a topology generator from a structure (gro, pdb) or chemical software output (gaussian, molpro) based on connectivity. Charges are also taken from population analysis or electric field fittings within the QM program.

`src/file_management/`: tools to manipulate structure files
* `fchk2gro`: a structure file converter from gro, pdb, g96, fchk, log(also the std ori)... to gro, pdb(including connectivity), g96, xyz... Kind of Babel with some support to Gaussian fchk and log files. 
* `gen_oniom`: generates [Gaussian's ONIOM](http://www.gaussian.com/g_tech/g_ur/k_oniom.htm) input from a GROMACS topology file, index file and pdb/gro snapshots. This could be useful to generate Gaussian inputs from a trajectory. This is still not tested, though!

`src/vibrations/`: 
* `check_diag`: diagonalize a Hessian provided within a gaussian log/fchk files or molcas UnSym file. Mainly intended to test diagonalization subroutines provided.



[NEXT: Installation](https://github.com/jcerezochem/molecular-tools/wiki/Installation)