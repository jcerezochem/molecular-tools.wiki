### Getting the code
You can download the code from: [https://github.com/jcerezochem/molecular-tools](https://github.com/jcerezochem/molecular-tools). You are encouraged to download the last [stable release](https://github.com/jcerezochem/molecular-tools/releases/tag/v0.1.1). Get either the zip or tar.gz and unpack it.

Of course, it is also possible to clone the git repository:

`git clone git://github.com/jcerezochem/molecular-tools`

### Quick installation guide

The project is packed with auto-tools. Therefore, to proceed with the installation just go to the project root folder and type:

`./configure --prefix /path/to/target/folder`

`make`

Up to here all files should be compiled. If you want them in `/path/to/target/folder/bin` type:

`make install`

It is also possible to install only some selected tools by going directly to the folder containing the desired tools and type the above commands there.

Some codes would need a lapack library (i.e. `liblapack.so`) in your system, so make sure you have one installed.