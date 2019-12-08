# Adopt C++ Core Guidelines

Details of where, how and points of special interest are supplied here. 

Enabling code analysis at build and choosing Microsoft All Rules has been applied for all projects and all configurations in this solution. This applies all of the C++ Core Guidelines checks for all code.

As a result of the steps above, the code has been reworked to apply the guidance wherever that is possible and appropriate. 

What remains _in the form of #pragma warning( disable : xxxxx )_ can be searched for and will be found to be enlightening.

Refer to _stdafx.h_ in deliverable or test projects. Here it can be seen that _gsl.h_ implements safe features using language features that we are warned against using ourselves. Fair enough. I have disabled the warnings that this header would otherwise raise. _gsl.hpp_ is a wrapper that preserves the integrity of the supplied header file whilst disabling the offending warnings.

Refer to _stdafx.h_ in test projects. A similar issue applies to _CppUnitTest.h_ and the response is the same
 (see _CppUnitTest.hpp_).

All other disabling of warnings are special cases where without the benefit of peer review I have assessed and made a judgment call that the warning is unwanted noise. 

Visual Studio version 16.4.0 is an improvement with respect to false positives, and the App3Dev warning disabling is currently oriented to this specific compiler version. If you are using a different version, the _clean build_ experience might be impaired.
 