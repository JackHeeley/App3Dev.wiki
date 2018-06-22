# Use PIMPL pattern/paradigm to encapsulate object implementation

Details of where, how and points of special interest _to be supplied_ here

The App3Dev project applies this guidance in the following places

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

   `spimpl::impl_ptr<impl> impl_;`

This is encapsulation via a private smart pointer to an internal class. Refer to [the author's blog](http://oliora.github.io/2015/12/29/pimpl-and-rule-of-zero.html) for a definitive description. This should make the code and concept more accessible. 



