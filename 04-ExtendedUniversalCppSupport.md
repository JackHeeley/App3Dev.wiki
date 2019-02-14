# Extended Support Library
This library exists to demonstrate the principle of preserving the _minimal viable feature set_ for the _**Basic Support Library**_. That principle (and therefore a separation betweeen basic and extended features) is important to manage the reuse costs. Basic support provides a single homogenized approach to writing modern C++ _business logic_ 'anywhere'. So it deliberately _excludes_ important technologies needed by fully formed solutions, things like database support, GUI tooling, and hardware manipulation and so on. What you happen to need from this extended set varies from project to project. The _ExtendedUniversalCppSupport_ library exists as a structural response to this need. The library content is limited and determined by the goals of this training example.

## Features
This particular **Extended Support Library** example adds features needed to achieve access to kernel devices (on Windows) and to allow efficient data capture from device to disk file. It does this mainly to show that modular decomposition based on recognizing conceptually different capabilities, or sets of features has value. It is worth the initial effort just for the for ease of maintenance that arises by decomposing support logic into manageable sets of features that are related in a strong way.

This library supplies _device_discoverer_ - a feature that allow kernel drivers for hardware to be identified on the system; and _device_ - an object presenting a generic representation of the basic interactions (open close read write and i/o control) that programs need when they interoperate with kernel devices. It also supplies (windows) memory mapped file support in _memory_mapped_file_ as an efficient way to provide and save a large data buffer. The memory mapped file feature avoids a large memory copy. _memory_mapped_file_ uses gsl::span as a modern c++ language way to represent the (single) memory buffer without resorting to widespread use of raw pointers.

The availability of these features in this library makes the building of _cd_rom_device_ (in the sample program) very easy to write, use, follow and maintain. This arises partly because the extended library approach achieves a good level of _'complexity encapsulation'_. Much of that is down to discipline of applying the PIMPL idiom in widespread fashion.

## Limitations
_device_discoverer_  is parameterized by supplying an INTERFACE_CLASS_GUID and moreover the definition of that GUID in this sample locks the _device_discoverer's interface_ to Windows. As a result the client business logic portability is also impacted in a small way. 

Note the (currently unused) presence of _utf8::convert::from_guid_ method in utf8_convert.cpp. This is preparation for replacing this Windows specific GUID parameter with a std::string. That is necessary but insufficient step towards the ambition to use ISO++17 compiler option to build SampleProgram.

_cd_rom_device_ builds a set of features which are limited to the purpose of this sample. It is in no way intended to expose the full functionality of the windows CDROM driver stack. Some CDROM devices do not support _lock_, _eject_ and _load_ by program.

_device_, as implemented by App3Dev, offers only synchronous device access (asynchronous device i/o has been dropped since App2Dev days). This is because modern C++ _standard futures_ offer an easier way to build asynchronous behaviour.

