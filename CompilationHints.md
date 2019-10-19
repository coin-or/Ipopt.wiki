# NOTE: This page hasn't been revised and updated for a while. Many of the instruction only apply to Ipopt 3.12 or earlier.

# Compilation Hints

Here we collect tips and tricks for compiling Ipopt.
We invite everybody to add to this page, particularly when you found a workaround for a difficult setting (if you don't mind, it would be nice if you could leave contact information in case someone has problems with your suggestions).

Please read also the [COIN-OR current issues page](https://projects.coin-or.org/BuildTools/wiki/current-issues) for hints on frequent problems.

# Windows

## Windows with Visual Studio 2005/2008 and Intel Fortran Compiler

Contributed by Chuck Teeter on 2009-07-16 (chuck.teeter@gmail.com)

Last updated on 2010-04-27

### General Notes

 * If you wish to use Ipopt as a Windows DLL and do not want to build it yourself, you can download the binary (win32 and/or x64) from the Ipopt download area.  This DLL incorporates the MUMPS linear solver.  If you then use this DLL for your own optimization projects, refer to the section below more details surrounding its proper use (ie, use the IpoptApplicationFactory() method).

 * The Ipopt distribution includes two different Visual Studio solutions.  The first, located under the 'v8' folder, builds Ipopt as a static library (libIpopt.lib).  The main assumption here is that all projects in the solution are built with C/C++ source files, so no FORTRAN compiler is required, unless you want to build MUMPS.  However, all other third-party FORTRAN source code(like MA27) must first be converted to C using f2c.

 * The second Visual Studio solution, located under the 'v8-ifort' folder, builds Ipopt as a Windows DLL, and is meant to incorporate MUMPS as the default linear solver.  The 'v8-ifort' solution also assumes that you will be using the Intel FORTRAN compiler to build MUMPS and any HSL code (MA27 or MA57) code that you might be using as well.  If you plan to use Ipopt with the AIMMS modeling system, it is recommended that you use the 'v8-ifort' solution, since it allows you to select multiple linear solvers at runtime (via AIMMS) without having to re-compile the solution.  Note that if you plan to build Ipopt as a DLL, you should use the IpoptApplicationFactory() method exported by the DLL to obtain an IpoptApplication pointer, rather than using the new operator.  This call looks something like this:

                SmartPtr<IpoptApplication> app = IpoptApplicationFactory();

                Once this is done, you can call the methods of the IpoptApplication object as you normally would.

 * The two Visual Studio solutions enable you to build Ipopt for both Win32 and x64 platforms.

 * The instructions below assume that you use the Visual Studio 2005/2008 IDE to build C/C++ projects and that you have the Intel Fortran Compiler, version 9 or later.  For my builds, I used Visual Studio 2008 Standard Edition and version 11.1 of the Intel Fortran Compiler.  I have also successfully used version 11.1 of the Intel C++ compiler with Visual Studio for my Ipopt builds.

 * All of my Ipopt-related projects were built using /MT for release builds and /MTd for debug builds.  Mixing different versions of runtime libraries will create all kinds of problems at the LINK stage - make sure that you are consistent with your choice(s).

 * The Visual Studio solution that comes with the Ipopt distribution was created using Visual Studio 2005.  If you are using Visual Studio 2008, the solution can be converted to VS 2008 format via a conversion wizard when it is first loaded.


### Compiling HSL Routines ('v8' Solution)

 * I was able to compile the HSL routines (MA27/MC19) by first running f2c.exe on the source files per the included Ipopt documentation.
 * Resist any temptation you might have to convert 4 byte REALs to 8 byte DOUBLEs after running f2c.  Ipopt assumes that no changes to the calling interface have been made by developers.
 * I get a couple of compiler warnings when building MA27 and MC19, having to do with operator precedence and possible data loss when converting from 'double or 'doublereal' to 'real'.  These can safely be ignored.


### Compiling Sequential Mumps ('v8' Solution)

 * I built Sequential Mumps using WinMumps, and it worked great.  Though I chose not to do so, building Parallel Mumps is a very similar process.  The only thing to keep in mind is that your directory structure must be set correctly for the Python script to work properly. Follow these general steps:

 * Create a folder 'MUMPS' under your Visual Studio\Projects directory.
 * Unzip the MUMPS source into this directory.  This will create a new directory 'MUMPS_4.8.4' under folder 'MUMPS'.
 * Unzip the WinMumps distribution into the 'MUMPS' folder.  This will create a new directory 'WinMumps-4.8' under folder 'MUMPS'.
 * In a DOS window, navigate to the 'WinMumps-4.8' directory and execute the Python script, substituting '4.8.4' (or most recent version) for '4.8.0' in the Python command string documented in the readme.html file.  Execution of this script will create the required VC and Fortran project files in the 'MUMPS' folder.
 * For Sequential MUMPS, the projects of interest are: dmumps_c, dmumps_fortran, libseq_c, libseq_fortran, mumps_common_c, and pord_c.  Each of these projects results in the building of a static library.  Each of these libraries must then be linked with the Ipopt project.  The dmumps_fortran library is the only one which calls into Metis.
 * I modified the resulting projects to use the same runtime libraries I had already selected for other libraries.
 * You may receive some compiler warnings related to structure alignment.  These can safely be ignored.

### Compiling Metis ('v8' Solution)

 * I collected all of the Metis source files into a single directory and created a single VC static library project to build them.
 * In order to get Metis to compile, I had to make a few minor changes to the source code:

 * I had to include a dummy "strings.h" line in the header file "metis.h" to satisfy the compiler.
 * In file "proto.h", I had to uncomment one of the function declarations in the section under `/* util.c */`.  However, I don't remember now which one it was.
 * I also had to define the symbol "_VC_", to prevent the inclusion of functions srand48() and drand48() which are not supported in Windows.
 * Expect a lot of compiler warnings, especially C4244: 'Conversion from 'double' to 'idxtype', possible loss of data'.  I get about 70 such warnings for both release and debug builds.

### Compiling Ipopt with MUMPS ('v8' Solution)

 * I had no problem compiling Ipopt with the default MA27 linear solver, but building it with MUMPS was a little trickier.
 * First, the IpOptConfig.h file must be modified.  The symbol 'COIN_HAS_MUMPS' must be added and defined or the MUMPS interface code will not be compiled.  Note that the existing 'HAVE_MUMPS' symbol in IpOptConfig.h is not referenced anywhere else in the Ipopt code, and will not be used for this purpose.
 * Second, make sure that you include the source files "IpMumpSolverInterface.cpp" and "IpTSymDependencyDetector.cpp" in your project or you will get 'Unresolved External' LINK errors when building.  The default Ipopt project that comes with the source distribution does not currently incorporate these files.
 * Finally, you will need to add some additional include directories for the definition of MUMPS symbols: MUMPS_4.8.4\include and MUMPS_4.8.4\libseq (for 'mpi.h').


## Compiling Ipopt using MinGW on Windows - Using GNU-GCC and gfortran

### This allows us to use MA57 and/or MUMPS that require F90

by Rodrigo Lopez-Negrete (rln`@`cmu.edu) Jun. 22, 2011

UPDATE: The following instructions I've tested using the latest MinGW. This comes with GNU-GCC v4.5.2 and it comes with Gfortran so there is no need to get thirdparty compilers as in the previous set of instructions. See further down to find the old method, if you have access to MinGW-5.1.6. Otherwise, the following instructions will hopefully work for you. I've tested this in a Windows XP machine.

In my case I got some errors during compilation. It seems that the configure script is adding a few extra spaces when specifying library paths. If you see these errors, please download the attached ipoptquickfix.sh script and execute it in your build folder.

* Download [MinGW](http://www.mingw.org/) and install (make sure you also install gfortran)
* Download [Ipopt tarball](http://www.coin-or.org/download/source/Ipopt/) and follow the instructions to get Thirdparty software
* Configure, compile and install Ipopt. If you get errors during compilation that are related to library paths you may need to download the attached ipoptquickfix.sh script and execute it in your build folder. In my case I created a build directory inside the Ipopt folder. Thus I configured the build using
   a. $../configure -C --enable-doscompile --disable-shared –enable-static _You may need to change this if you want the Matlab inteface. See below._
   b. Build (if you have multiple cores you can speed this up adding the flag -j#cores, eg make -j2 for two cores)
   a. $ make && make test
   b. If no errors are found:  $ make install
   c. If you get errors during compilation copy the ipoptquickfix.sh file to your build folder and execute it:
       * $ chmod 755 ipoptquickfix.sh
       * $./ipoptquickfix.sh
       * $ make && make test && make install
* If you had the ASL files this also generates the AMPL executable. Moreover, if you link to this library or use the AMPL executable, and you need to execute them in other PC's (that don't have your installation of MinGW) you also need to copy and share the following libraries:  libgcc_s_dw2-1.dll,   libpthread-2.dll,  libgfortran-3.dll, and libstdc++-6.dll.


### Quick fix script
To use the script, copy the following code into a text file called ipoptquickfix.sh, change permissions so it is executable, and run it in the build folder. This should fix the added whitespace in the library path specifications.

```

files=`find . -name 'Makefile'`
echo $files
for f in $files
do
  echo 'Fixing ' $f
  sed -e 's#-Lc\ /m#-Lc/m#g' $f > $f.temp
  mv $f.temp $f
done

files=`find . -name 'Makefile.in'`
echo $files
for f in $files
do
  echo 'Fixing ' $f
  sed -e 's#-Lc\ /m#-L/c/m#g' $f > $f.temp
  mv $f.temp $f
done
```


## Compiling the Matlab Interface using MinGW on Windows - With GNU-GCC and gfortran

### This allows us to use MA57 and/or MUMPS that require F90


'Read this before using these steps!

''Note that the following instruction can be used with both the old and new versions of MinGW. However, there are some messages in the mailing list that suggest that it is no longer possible to do so using the old version. However, if you have it and wish to try it, see below for instructions on how to first get the IPOPT executables and libraries using MinGW-5.1.6. Otherwise, follow the instructions above for the new version of MinGW, and then the following instructions to generate the Matlab interface. I've tested this in a Windows XP machine with Matlab 2009a.

by Rodrigo Lopez-Negrete (rln`@`cmu.edu) Jun. 22, 2011

Note that almost no support is given to windows users for compiling this interface. Therefore, what follows is based on my experience building it, and, _unfortunately, these instructions may not work for everyone._

First you will need [MinGW](http://www.mingw.org/) and [gnumex](http://gnumex.sourceforge.net), please refer to the [Matlab Interface](https://projects.coin-or.org/Ipopt/wiki/MatlabInterface) wiki for more information. Also, remember to add c:\mingw\bin to your path before compiling the Matlab Interface.

When compiling Ipopt I used the following configuration flags. These may not be necessary, however I haven't tested other combinations yet.

```
 $ ../configure --enable-doscompile --disable-shared –-enable-static \
                ADD_CXXFLAGS="-fexceptions" ADD_CFLAGS="-fexceptions" ADD_FFLAGS="-fexceptions"
```

Once Ipopt has been compiled, and you have generated the libraries and mexopts.sh from gnumex we can proceed.

* First copy the mexopts.bat file generated by gnumex in $IPOPT/build/Ipopt/contrib/Matlabinterface/src

* Edit the makefile so that the following variables are set as follows.

 *Note* that in my case, I'm using a 32 bit computer, and  I have Matlab 2009a, but you should set this according to your CPU architecture and Matlab version.
   a. MATLAB_HOME = /c/PROGRA~1/MATLAB/R2009a/
   b. MEXSUFFIX   = mexw32
   c. MEX = $(MATLAB_HOME)/sys/perl/win32/bin/perl.exe $(MATLAB_HOME)/bin/mex.pl
   d. remove the -cxx flag from MEXFLAGS

* Edit the mexopts.sh file that you previously copied so that the following variables are set as follows
   a. set GM_MEXLANG=cxx
   b. set GM_ADD_LIBS=-llibmx -llibmex -llibmat -LC:/MinGW/msys/1.0/home/testnew/IPOPT_t_sm/build/lib -lipopt -lcoinmumps -lpthread -Lc:/mingw/bin/../lib/gcc/mingw32/4.5.2 -Lc:/mingw/bin/../lib/gcc -Lc:/mingw/bin/../lib/gcc/mingw32/4.5.2/../../../../mingw32/lib -Lc:/mingw/bin/../lib/gcc/mingw32/4.5.2/../../.. -L/mingw/lib -lgfortranbegin -lgfortran -lmingw32 -lmoldname -lmingwex -lmsvcrt -luser32 -lkernel32 -ladvapi32 -lshell32 -lcoinmetis -lcoinblas -lcoinhsl -lcoinlapack  -lcoinblas  -lm

 *Note* that the first path is the full path to your compiled Ipopt library, and you should *change this according to your own settings*. The same goes for the paths related to the compilers, in case you do not have the same version (i.e., in this case 4.5.2).
   c. set COMPILER=g++

* Now you can type make so that the interface is generated.

* Moreover, if you need to execute this in other PC's (that don't have your installation of MinGW) you also need to copy and share the following libraries:  libgcc_s_dw2-1.dll,   libpthread-2.dll,  libgfortran-3.dll, and libstdc++-6.dll.



## OLD VERSION to Compile Ipopt using MinGW on Windows - Using GNU-GCC and gfortran

### This allows us to use MA57 and/or MUMPS that require F90

This is the old method that requires MinGW-5.1.6.

''Note that recent messages in the mailing list show that these steps only work with previous versions of MinGW.
When I first wrote this I installed MinGW using their _MinGW-5.1.6.exe_ installer. It seems that when using the new
mingw-get-inst*.exe installer, the following steps don't work properly. My suggestion is to use MinGW-5.1.6.exe if you can find it. Otherwise, in the mailing list there are some that have been able to compile using the newer version of MinGW.


by Rodrigo Lopez-Negrete (rln`@`cmu.edu) Apr. 20, 2010

 * Download [MinGW](http://www.mingw.org/) and install
 * Download [MSys](http://www.mingw.org/wiki/MSYS) and install
 * Download [MinGW/TDM](http://www.tdragon.net/recentgcc/) compilers, version 4.3.2-tdm-2 (I've tried other versions, and they don't work)
   a. gcc-4.3.2-tdm-2-core.tar.gz
   b. gcc-4.3.2-tdm-2-g++.tar.gz
   c. gcc-4.3.2-tdm-2-fortran.tar.gz
 * Extract the compiler files with
   a. $ tar xzf gcc-4.3.2-tdm-2-core.tar.gz -C /mingw
   b. $ tar xzf gcc-4.3.2-tdm-2-g++.tar.gz -C /mingw
   c. $ tar xzf gcc-4.3.2-tdm-2-fortran.tar.gz -C /mingw
 * Backup libstdc++* just in case
   a. $ cp /mingw/lib/libstdc++.a /mingw/lib/libstdc++.a.orig
   b. $ cp /mingw/lib/libstdc++.la /mingw/lib/libstdc++.la.orig
 * Copy libstdc++.* to /mingw/lib
   a. $ cp /mingw/lib/gcc/mingw32/4.3.2/libstdc++* /mingw/lib/
 * Download [Ipopt tarball](http://www.coin-or.org/download/source/Ipopt/) and follow the instructions to get Thirdparty software, and to compile it.
 * In my case I created a build directory inside the Ipopt folder. Thus I configured the build using
   a. $ ../configure -C --enable-doscompile --disable-shared --enable-static
 * Build (if you have multiple cores you can speed this up adding the flag -j#cores, eg make -j2 for two cores)
   a. $ make && make test
   b. If no errors are found:  $ make install
If you had the ASL files this also generates the AMPL executable. Moreover, if you link to this library or use the AMPL executable, and you need to execute them in other PC's (that don't have your installation of MinGW) you also need to copy the pthreadGC2.dll.



# Mac OS X

Nov 19, 2013 Dominique Orban reported that there is now a formula for IPOPT as part of !Homebrew/Science. Installing is a matter of saying:
```
	brew tap homebrew/science   # if not already done
	brew install ipopt [--with-openblas]
```
-----

Nov 7, 2011 [Ipopt on Mac OS X](https://projects.coin-or.org/Ipopt/wiki/Ipopt_on_Mac_OS_X) contains detailed Mac OS X build notes, including Matlab interface, by Ray Zimmerman (rz10`@`cornell.edu).
-----
by Rodrigo Lopez-Negrete (rln`@`cmu.edu) Aug. 15, 2010

These are the steps I use for compiling Ipopt on my Macbook pro. I've got an Intel processor, and I'm using Mac OS X Snowleopard 10.6.4. Unfortunately, these instructions may not work for older systems.

1. Install XCode. This is included in the Mac OS installation disks or it can be downloaded.
2. Install the GNU GCC compilers from http://hpc.sourceforge.net/. Choose gcc-snwleo-intel-bin.tar.gz, and follow the instructions in the site.
2(b).  Make sure you install both the gcc and gfortran packages, as the versions of both compilers need to match for a successful compilation.
3. Download Ipopt and the required Thirdparty packages.
4. Create a build directory, cd into it, and configure Ipopt using:
```
    $../configure -C  CC="gcc -m32" CXX="g++ -m32" F77="gfortran -m32" \
      ADD_CXXFLAGS="-mmacosx-version-min=10.5 -fno-common -fexceptions -fPIC" \
      ADD_CFLAGS="-mmacosx-version-min=10.5 -fno-common -fexceptions -fPIC" \
      ADD_FFLAGS="-mmacosx-version-min=10.5 -fPIC -fno-common" \
      LDFLAGS="-flat_namespace"
```

5. Now you can run make, make test, make install as needed.


# NEC/SuperUX

On some NEC/SuperUX systems, at appears necessary to add the C++ compiler flag `-Tnoauto-local`


# Calling Ipopt from .NET code

by Anders Gustafsson, anders at cureos dot com, December 20, 2011.

I have developed a small and simple C# interface to Ipopt and made it available under the Eclipse Public License on Github, [https://github.com/cureos/csipopt]. If the code is contained in a class library, the Ipopt interface can be called from practically any .NET language. The interface is applicable to .NET Framework 2.0 or later, or corresponding Mono versions.

Pre-compiled .NET class libraries are contained in a zip archive, which can be downloaded from here: [https://github.com/cureos/csipopt/releases]. Source code can be obtained here: [https://github.com/cureos/csipopt].

To successfully run an application that is calling the C# Ipopt interface, a dynamic linked library of Ipopt is additionally required. Pre-compiled libraries can be downloaded from the [Ipopt directory](http://www.coin-or.org/download/binary/Ipopt/) of the COIN-OR binary distribution project.

Download binaries suitable for your platform, unpack the compressed Ipopt binary archive, from the folder _.\lib\PLATFORM\release_ (where PLATFORM is _win32_ or _x64_) copy the _Ipopt*.dll_ files and place them alongside the Ipopt application or in a folder that is accessible from the system path.

To use the C# interface in your own code, simply copy the files _Ipopt*.cs_ to your class library. (Potentially, you may need to edit the references to _Ipopt39_.)

To demonstrate how the C# Ipopt interface can be applied, the source code from the _Github_ project page contains a few examples. There are also batch scripts for building a class library and applications from the Visual Studio and Mono command prompts. For additional information on how to use _csipopt_, consult the _csipopt wiki_: [https://github.com/cureos/csipopt/wiki]

# ThirdParty get-scripts

If you are having firewall issues with `wget`, try opening the
`get.<library>` scripts and replace the line `wgetcmd=wget` with
`wgetcmd="wget --passive-ftp"`.

If you are getting permissions errors from `tar`, try opening the
`get.<library>` scripts and replace any instances of `tar xf` with
`tar --no-same-owner -xf`.
