# About microide installation proccess

Installation proces may be divided into two basic steps:
In first step we are installing binary files.<br>
<br>
<b>Toolchains:</b>
- ARM GCC toolchain for embedded development
- GCC for wintows it will be MinGW and on linux we are using native installation
- clang/LLVM
 
<b>Other Tools:</b>
- OpenOCD tool that allow you to download flash imaged into chips, this tool is also used for debuging
- Doxygen is used to generate documentation from code
- Graphis is additional component for Doxygen, it allow to create graphs inside doxygen output files
- Cppcheck tool used for static analizys of your code

Second step is to install IDE with all required plugins.
We are using eclipse as an IDE and to install it we are using eclipse oomph installer with created own product files.


 