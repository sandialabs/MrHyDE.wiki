# Third Party Libraries
MrHyDE is built upon Trilinos, which does require a few third-party libraries.  Most of these libraries should be available on any HPC system through modules, or on a Mac using Homebrew.  Before downloading MrHyDE and Trilinos, we suggest loading or installing these the following third party libraries: _CMake, openmpi, zlib, netcdf, pnetcdf, Boost, HDF5 (probably mpi version), libx11, ninja_.
As of December 2024, Trilinos and MrHyDE are able to build on a Mac laptop using the Homebrew installed versions of these libraries.  It might be possible to build Trilinos using older versions, but certain minimum versions are required for certain Trilinos packages.  In addition, there are sometimes issues with HDF5 and HDF5-mpi both installed on the same machine and Trilinos failing to find the correct one.  This can usually be mitigated by setting the appropriate library directory in the Trilinos configure script (see below).

MrHyDE can be built using gcc, Intel, or Clang compilers.  On a mac, we recommend Clang, but on the HPC systems there is little difference between the three.  Some specialized algorithms in Trilinos may perform better using the Intel compilers, but MrHyDE does not often use these algorithms.

While MrHyDE uses Trilinos extensively, it treats Trilinos like another third-party library and does not use the tribits tools to build along-side Trilinos.  This is by design and allows use to utilize other third-party packages if we need to.

# Downloading Trilinos
Trilinos is an open source collection of packages stored on GitHub. The repository can be cloned using:

`git clone https://github.com/trilinos/Trilinos.git`

# Downloading MrHyDE
MrHyDE is an open source software framework currently stored in a repository on Sandia’s external github site.
The repository can be cloned using:

`git clone git@github.com:sandialabs/MrHyDE.git`

