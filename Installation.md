# Getting the code
You can download the code from: [https://github.com/jcerezochem/molecular-tools](https://github.com/jcerezochem/molecular-tools) (where a tarbar from the last snapshot is [provided]()). You are encourage to better download the last [stable release]().

# Quick installation guide

The project is packed with auto-tools. Therefore, to proceed with the installation just go to the project root folder and type:

`./configure --prefix /path/to/target/folder`

`make`

Up to here all files should be compiled. If you want them in `/path/to/target/folder/bin` type:

`make install`

It is also possible to install only some selected tools by going directly to the folder containing the desired tools and type the above commands there.

Some codes would need a `lapack` library in your system, so make sure you have one installed.