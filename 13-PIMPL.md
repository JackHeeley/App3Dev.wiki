# Use PIMPL pattern/paradigm to encapsulate object implementation

Details of where, how and points of special interest are supplied here.

The App3Dev project applies this guidance in the following places:

* file_logger
* SystemError
* CdromDevice
* Device
* DeviceDiscoverer
* MemoryMappedFile

If you inspect the .hpp files for these objects you will find

`private:`

   `///<summary> forward reference to private implementation.</summary>`

   `class impl;`

   `///<summary> smart unique pointer to private implementation.</summary>`

   `///<remarks> with default copy, move and compare support.</remarks>`

   `spimpl::unique_impl_ptr<impl> pimpl;`

This is encapsulation via a private unique pointer to an internal class. Refer to [the spimpl author's own blog](http://oliora.github.io/2015/12/29/pimpl-and-rule-of-zero.html) for a definitive description. This should make the code and concept more readily accessible. Thereafter, the half dozen examples I provide here show both [rule-of-five](https://en.wikipedia.org/wiki/Rule_of_three_(C%2B%2B_programming)) and rule-of-zero classes being given the spimpl treatment.

### Notes
1. Some C++ Core Guidelines warnings are reported against the _spimpl.h_ header (in some situations). It appears to me that std::forward is unable to track _noexcept_ qualifiers, and that this unavoidably leads to false (or true) positives. I've given this point _some_ attention, but can't claim to have found any rigorously correct treatment. Offending warnings have been disabled in the interest of reporting clean builds with my own code base. _spimpl.hpp_ is a wrapper for _spimpl.h_ that preserves the original header unedited. _All such instances of disabling warnings should always be peer reviewed and assessed with a consensus view._

2. Notice that rule-of-five and rule-of-zero apply to the encapsulated internal impl class, but when rule-of-five applies it doesn't spill over into more boiler plate code being needed in the exposed bridging class. This might not be what you initially expect. Don't be tempted to provide unnecessary code.

3. Notice that inheritance relationships are interesting! The relationship is (almost) not expressed at all between exposed bridging pimpl classes, which are usually individually self-contained. However the derived impl class inherits from the exposed bridging pimpl class of its parent. How else? The parent impl is fully enclosed encapsulated. Look at _cd_rom_device_ and _device_ for an example of this.

4. Notice that _device_type_directory_ is a SINGLETON, not a full PIMPL, but it shares the design concept of bridging to an inner impl class to encapsulate the platform logic.

The big special case here is _file_logger_ which, although it is pimpl, also implements a virtual base _logger_ where _logger_ is a header only class providing an interface pattern. Because of that fact, the file_logger inheritance relationship with logger is also exposed to view in the _file_logger_ header.

