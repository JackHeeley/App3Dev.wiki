# Favour smart pointers and avoid raw pointers

Details of where, and how smart pointers are used (and raw pointers avoided) and other points of special interest are supplied here.

## Smart pointers 

Refer to _device_discoverer.hpp_ This is an spimpl class and (as with the other spimpl classes provided) it uses a smart std::unique_ptr<T> as a safe alternative avoiding raw pointers to bridge to the internal impl class.

_device_discoverer.hpp_ also uses a std::reference_wrapper<> to effect a safe copy of a unique_ptr to a container type (std::map) and thereby to transfer ownership of the map during default copy and move operations.

Refer to _logger_factory.hpp_ logger_factory.getInstance() is a static method that returns a std::shared_ptr<logger_interface> for logging purposes. This allows multiple clients to simultaneously reference an abstract logger, and to call the concrete logging methods that have been provided, with implementation method discovery occurring at runtime.

Refer to cd_rom_device.get_image() and memory_mapped_file.get_span() to see examples of gsl::span<T> being used to avoid passing a raw pointer and length as function parameters or return values. Refer also to UnitTestCdRomDevice.cpp and specifically the commented out TEST_METHOD(TestCdromDeviceReadImage). Here is an example of passing a std::vector as a gsl::span parameter with implicit typesafe conversion and length checking taking place.

In all the preceding circumstances raw pointers have been eschewed, in favour of safer smart pointer solutions. Moreover, _with just one exception_, the only raw pointers to be found outside pimpl classes are _const char*_ to zero terminated strings, as returned by functions such as std::exception.what(), or as required by utf8::assert::IsTrue(), IsFalse()... parameters _although with the latter cases, string literals are more common_.

## Raw pointers

Look now at the internal impl classes in any of the spimpl objects. These rely heavily on legacy API's _often actually 'C' code_. For example _device_discoverer_ uses the windows setupAPI interface to interrogate the windows system's internal database of active devices. 

In these circumstances (enclosed and localized in a pimpl) the continued use of raw pointers is safe enough, a logical choice, and quite possibly the only option available. 

The exception mentioned in the last paragraph of the smart pointer description is the _device_ class (function parameter frames). _Device_ has no modern c++ clients (except for its own unit test). In fact the only client for _device_ is the **private impl** of _cd_rom_device_ which derives from _device_ using inheritance. This client code uses legacy API's, so legacy style is a more natural choice for the _device_ API. In _device_ reuse situations, a similar argument would still apply. The only reason for _device_ to expose modern c++ parameter frames is the general _guidance_ 'rule', so in this case it makes more sense to consider context, relax the rule, and do the sensible thing here. 

This is an example of how _in general_ the guidance provided here should be adopted _as a good default approach_, but should not be adhered to _ideologically_ especially when the motivating arguments are _not dominating_ in a particular situation.

