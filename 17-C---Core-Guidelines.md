# Adopt C++ Core Guidelines

Details of where, how and points of special interest are supplied here. 

Enabling code analysis at build and choosing Microsoft All Rules has been applied for all projects and all configurations in this solution. This applies all of the C++ Core Guidelines checks for all code.

As a result of the steps above, the code has been reworked to apply the guidance wherever that is possible and appropriate. 

What remains _in the form of #pragma warning( disable : xxxxx )_ can be searched for and will be found to be enlightening.

Refer to _stdafx.h_ in deliverable or test projects. Here it can be seen that _gsl.h_ implements safe features using language features that we are warned against using ourselves. Fair enough. I have disabled the warnings that this header would otherwise raise.

Refer to _stdafx.h_ in test projects. A similar issue applies to _CppUnitTest.h_ and the response is the same.

All other disabling of warnings are special cases where without the benefit of peer review I have assessed and made a judgment call that the warning is unwanted noise. 

Refer for example to _cd_rom_device.cpp_. While the constructor body could be _noexcept_, the initialization list invokes object constructors which can throw in very rare situations. The warning that constructors should be declared _noexcept_ has been disabled here, rather than make a false promise or generate unwanted noise during builds.

In other cases (destructors) a _noexcept_ qualifier has been added, and exceptions from functions invoked by the destructor are caught and dismissed. This treatment isn't enough though to supress a (now) false positive, and again a warning is disabled to avoid noise.



 