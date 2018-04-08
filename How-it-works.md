# About microide installation process

Installation proces may be divided into two basic steps.<br>
In first step we are installing binary files.<br>
<b>Toolchains:</b>
- [ARM GCC toolchain](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm) for embedded development
- platform dependent [GCC](https://gcc.gnu.org/) compiler, on windows it will be [MinGW](http://mingw-w64.org) and on Linux we are using native installation
- [clang/LLVM](http://clang.llvm.org/)
 
<b>Other Tools:</b>
- [OpenOCD](http://openocd.org/) tool that allow you to download flash imaged into chips, this tool is also used for debugging
- [Doxygen](http://www.doxygen.org/) is used to generate documentation from code
- [Graphviz](http://www.graphviz.org/) is additional component for Doxygen, it allow to create graphs inside doxygen output files
- [Cppcheck](http://cppcheck.sourceforge.net/) tool used for static analysis of your code
- msys is a set of programs allowing to build programs, it contain files like make etc. This is part of MinGW project.
- clang-format this is a part of clang/LLVM toolchain that is used for code formatting.

Second step is to install IDE with all required plug-ins.
We are using eclipse as an IDE and to install it we are using eclipse oomph installer with created own product files.
List of eclipse plug-ins:
- [eclox](https://anb0s.github.io/eclox/) plugin used for integrate doxygen with eclipse.
- [CppStyle](http://www.cppstyle.com/) plugin used to integrate clang-format with eclipse.
- [GNU MCU Eclipse](https://gnu-mcu-eclipse.github.io/) plugins that integrate ARM toolchain and OpenOCD with eclipse.
- [cppcheclipse](https://github.com/kwin/cppcheclipse/) plugin used to integrate Cppcheck with eclipse

# Linux installation

# Windows installation
After selecting components to install, installer will download all required installers to your <b>Document</b> directory. All files will be stored in microIDE_installer folder. We are storing this files because sometimes downloading of some files may fail so when you will restart installer only missing files will be downloaded. <br>
<b>Note:</b> Currently we don't check if file was downloaded properly. In case of corrupted file you have to remove it from <b>microIDE_installer</b> directory.

 