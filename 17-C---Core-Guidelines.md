# Adopt C++ Core Guidelines

Details of where, how and points of special interest are supplied here. Firstly note that the nuget Microsoft GSL package is now deprecated, and contains an obsolete gsl. The current Microsoft GSL (version 3.0.1 at time of writing) is available on github as a vcpkg managed package. 

You can (and probably should) research and understand how to use vcpkg to maintain your build environment (vcpkg is also on github), and thereby keep external build dependencies (like gsl) up-to-date in a controlled way. But this is an unreasonable burden for beginners, and would impact the "out-of-box" experience with App3Dev. 

But to streamline the "getting started" procedure for App3Dev, the required gsl headers (at version 3.0.1) have simply been copied into the App3Dev solution space and the (gsl) sub-directory has been added to the project include paths (See _**<Project> Properties -> C/C++ -> General -> Additional Include Directories**_). There are no libraries or linking steps required.

Enabling code analysis at build and choosing Microsoft All Rules has been applied for all projects and all configurations in this solution. This applies all of the C++ Core Guidelines checks for all code.

As a result of the steps above, the code has been reworked to apply the guidance wherever that is possible and appropriate. 

What remains _in the form of #pragma warning( disable : xxxxx )_ can be searched for and will be found to be enlightening.

Refer to _stdafx.h_ in deliverable or test projects. Here it can be seen that _gsl.hpp is included. _gsl.hpp_ is a wrapper that preserves the integrity of the supplied header file whilst disabling any warnings that the header itself raises. _#include <gsl/gsl>_ implements safe features using language features that we are warned against using ourselves. Fair enough. I have used the wrapper file to disable the warnings that the gsl header would otherwise raise.

Refer to _stdafx.h_ in test projects. A similar issue applies to _CppUnitTest.h_ and _spimpl.h_ and the response is the same
 (see _CppUnitTest.hpp_).

All other disabling of warnings are special cases where without the benefit of peer review I have assessed and made a judgment call that the warning is unwanted noise. 

Visual Studio version 16.4.2 is an improvement with respect to false positives, and the App3Dev warning disabling is currently oriented to this specific compiler version. If you are using a different version, the _clean build_ experience might be impaired.
 