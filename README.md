# GNAT Commons Builds

Infrastructure for building GNAT Commons releases. Use the top-level `./anod` python script in a virtual environment.

On Windows / MSYS2, scripts should be located in a path that is the same in Windows and UNIX conventions, such as `C:/aaa` / `/aaa`.

Binaries will be available under [Releases](https://github.com/AdaCore/GNAT-Commons-Builds/releases). Alire integration will be available in the near future.

## Supported environments
- Linux, x86-64 and Aarch64
- Windows, x86-64

## Supported tools
- GNAT compiler

## Roadmap
- gnatprove
- Cross compilers
- macOS support
  

# What is GNAT Commons?
GNAT Commons is a distribution of the GNAT compiler with accompanying tools that follows the feature set and version number of AdaCore's GNAT Pro for Ada compiler. There will be three releases per year: <year>.0, usually in the fall before <year>, which is a pre-release, <year>.1 in the spring and <year>.2.

The goal of GNAT Commons is to facilitate collaboration between community and industry users of the GNAT compiler. More information is available on the (AdaCore blog)[https://www.adacore.com/blog].

GNAT Commons is available under the GNU General Public License (GPL) version 3 or later, with the GCC Runtime Library exception, version 3.1.

# GNAT Commons vs GNAT in the GNU Compiler Collective
AdaCore maintains GNAT in as part of the GCC releases as well, that commitment remains. Users can decide themselves as to which distribution of the compiler they wish to use.

# Where to get support
There are a number of avenues to get support on Ada in general:
- (Ada Forum)[https://forum.ada-lang.io/]
- (Reddit)[https://www.reddit.com/r/ada/]
- Issues on this repository if the issue is related to this particular build of the compiler
