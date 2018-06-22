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

This is encapsulation via a private smart pointer to an internal class. Refer to [the author's blog](http://oliora.github.io/2015/12/29/pimpl-and-rule-of-zero.html) for a definitive description. This should make the code and concept more accessible. Thereafter the half dozen examples I provide here show both [rule -of-five](https://en.wikipedia.org/wiki/Rule_of_three_(C%2B%2B_programming)) and rule-of-zero classes being given the spimpl treatment.

### Notes
1. Some C++ Core Guidelines warnings are reported against the header (in some situations). It appears to me that std::forward is unable to track _noexcept_ qualifiers leading to false (or true) positives. A rigorous treatment involves following up on each instance, and either:

   * disabling the false positive warning and expressing _noexcept_ or
   * accepting the warning and not qualifying the method as _noexcept_

I've given this point _some_ attention, but can't claim to have been rigorous about it. That would entail a peer review of all disabled warnings.

2. Notice that rule-of-five and rule-of-zero apply to the encapsulated internal impl class, but when rule-of-five applies it doesn't spill over into more boiler plate code being needed in the exposed bridging class.

3. Notice that inheritance relationships are interesting! The relationship is not expressed at all between exposed bridging classes, which are all individually self-contained. However the derived impl class inherits from the exposed bridging class of its parent. How else? The parent impl is fully enclosed encapsulated.




