### Getting the code
You can download the code from: [https://github.com/jcerezochem/molecular-tools](https://github.com/jcerezochem/molecular-tools). You are encouraged to download the last [stable release](https://github.com/jcerezochem/molecular-tools/releases/tag/v0.1.2). Get either the zip or tar.gz and unpack it.

Of course, it is also possible to clone the git repository:

`git clone git://github.com/jcerezochem/molecular-tools`

### Quick installation guide

The project is packed with auto-tools. But since this repository does not contain the distributed package (instead, it contains all the development tree), you would have to use autoconf/automake first. To do so (providing you have these tools installed, simply run the `autotoolize` script, included in the root folder. This would create adequate `configure` and `Makefile`s for your system. Before going applying the script you may want to change the `AC_PREFIX_DEFAULT` variable in `configure.ac` (change the path or simply remove it). Note that `autotoolize.sh` does also a trick to fix the check for intel MKL libraries.

After that, proceed with the installation the usual way:

`./configure --prefix=/path/to/target/folder`

The option `--prefix` is mandatory if you did not change `AC_PREFIX_DEFAULT`, since the actual default will almost for sure give an error.

`make`

Up to here all files should have been compiled. If you want them in `/path/to/target/folder/bin` type:

`make install`

It is also possible to install only some selected tools by going directly to the folder containing the desired tools and type the above commands there.

Some codes would need a lapack library (i.e. `liblapack.so`) in your system, so make sure you have one installed. The LAPACK implementation within Intel MKL library can also be used (currently, only 64bit versions are supported by the configure script). In order to do it, first, you should make the MKL library path visible to the compiler. To that end you may write:

`export LIBRARY_PATH=$LIBRARY_PATH:/path/to/mkl/lib`

If you have the `locate` utility, the path to MKL can be find by `locate libmkl_intel_lp64.so`.

The `./configure` script have some support to allow the use of MKL libraries instead of `liblapac.so`, to enable it type:

`./configure --prefix=/path/to/target/folder --with-mkl`
