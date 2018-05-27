# Solution and Projects 
App3Dev solution has three runtime projects... 

* SampleProgram - a command line ansi c++14 main program, using a custom (windows) user mode cdrom device 
* BasicUniversalCppSupport - a dll providing standard infrastructure to support writing and testing programs 
* ExtendedUniversalCppSupport - a dll providing kernel mode device access and memory mapped file support

These are supported by three corresponding unit test projects...

* UnitTestSampleProgram - tests for the sample program
* UnitTestBasicUniversalCppSupport - tests for the support library
* UnitTestExtendedUniversalCppSupport - tests for the special extensions to the support library

## Business Logic objectives
A common goal of development is to have easily portable business logic, and a business logic domain that can be understood and maintained without the need to first acquire platform implementation expertise. In this sample _business logic_ is exemplified by main.cpp. This code makes use of pure ansi c++14, STL, and app3Dev 'standard' logging and structured exception handling, all following the _utf8 everywhere_ paradigm.

## Support Logic objectives
The support logic is supplied here as dlls containing objects which are isolated from their clients using PIMPL idiom.
In theory this decouples business logic clients from support logic dll's allowing either to be modified and replaced independently of the other. In this case, no great effort has been taken to test that theory with this code base, but I expect it to hold true for code _built with the same tooling and project settings_.

### Encapsulation
Note that the principle of encapsulating (windows) platform specific code within "impl" parts of code generally applies, but the problem of isolation of platform dependent code is larger than this factor alone, largely due to convenience of including system headers, and cascade effects. Because platform independence isn't critical here, we haven't always gone the full distance here. 

Note that the sample program component "cd_rom_device" straddles the encapsulation boundaries. I located it in the app rather than the extension dll, but good argument could also be made that it fits better as part of the extension dll. In any case notice that it has internally encapsulated platform dependencies, and that makes the sample program code base 'windows specific' (as does the build tools chain). This source dependency isn't shared by "main" which is (almost) pure ansi c++14, and is the example I provide for writing business logic. However main's portability is also compromised by using the windows specific **GUID_DEVINTERFACE_CDROM** to identify the device class. These are pragmatic choices made for this sample. 

Moving cd_rom_device to the extension dll, and wrapping the windows platform GUIDS within a private App3Dev GUID database are obvious solutions to these limitations, that you could apply if perfect source (or even binary) portabilty is a goal for you. Here we are more interested in showing the issues that influence this goal, so these residual problems are left as instructional points.
