### Getting the code
You can download the code from: [https://github.com/jcerezochem/molecular-tools](https://github.com/jcerezochem/molecular-tools). You are encouraged to download the last [stable release](https://github.com/jcerezochem/molecular-tools/releases/tag/v0.1.2). Get either the zip or tar.gz and unpack it.

Of course, it is also possible to clone the git repository:

`git clone git://github.com/jcerezochem/molecular-tools`

### Quick installation guide

The project is packed with auto-tools. Therefore, to proceed with the installation just go to the project root folder and type:

`./configure --prefix=/path/to/target/folder`

The option `--prefix` is mandatory, since the default will almost for sure give an error.

`make`

Up to here all files should have been compiled. If you want them in `/path/to/target/folder/bin` type:

`make install`

It is also possible to install only some selected tools by going directly to the folder containing the desired tools and type the above commands there.

Some codes would need a lapack library (i.e. `liblapack.so`) in your system, so make sure you have one installed. The LAPACK implementation within Intel MKL library can also be used (currently, only 64bit versions are supported). In order to do it, first, you should make the MKL library path visible to the compiler. To that end you may write:

`export LIBRARY_PATH=$LIBRARY_PATH:/path/to/mkl/lib`

If you have the `locate` utility, the path to MKL can be find by `locate libmkl_intel_lp64.so`.

The `./configure` script have some support to allow the use of MKL libraries instead of `liblapac.so`, to enable it type:

`./configure --prefix=/path/to/target/folder --with-mkl`

In order to test MKL, several libraries need to be called together. Within the `autoconf` procedure, I couldn't make it work properly and so I used a shortcut, consisting in post-processing the `./configure` script once it is generated. Therefore, the `./configure` script provided in the distribution cannot be generated from the corresponding `./configure.ac`. This could be a problem if your autotools version is not the same used to generate the distribution. In such a case, your system will probably re-generate `./configure` from `./configure.ac`. This new `./configure` needs to be patch following the mentioned shortcut to make it work. To allow this possibility, the script `autotoolize.sh` (which performs `autoconf` and modifies `configure` afterwards) is provided and should be run, either from the root directory (`./autotoolize.sh`) or from any project folder (`../../autotoolize.sh`).

If you make it work, proceed with the installation as explained above.
