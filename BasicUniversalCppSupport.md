# Basic Support Library

Ansi C++14 with STL represents a huge step towards being able to write reasonably portable and reusable applications across a range of platforms and architectures. 

Those engaged upon large and truly portable edifaces might want to go down the path of _**Boost**_ but for many purposes this has an unattractive attendant cost. Boost is huge, needs an even greater training effort to master. Hand deployment and configuration of development tools can lead to divergent toolchains, and difficult integration issues. Alternatively (with boost in-repo) check-in/out times can be heavy and workrounds can distort the optimal core development process.

For small to medium projects, rather than going for it all, the _minimum portable support set_, allowing practical ansi c++14 solutions to be built, can be combined with additional _home-grown_ support libraries that target technologies that the solution uses. This is what the **BasicUniversalCppSupport** dll aims to provide.

## Features
Issues so basic to language as character sets have been resolved in multiple ways at historical points in time and on physically different platforms and environments. This affects all manner of language features. The _cross-cutting_ issue of having common ways to process _system error_, _exception message_, and _logging message_ texts is the factor that determines most of the content of this library. These have been resolved using the _utf8 everywhere_ paradigm. 
The objects _exception_, _file_logger_, _logger_ and _system_error_ respond to these direct needs.

When applying the utf8 everywhere paradigm on a platform (such as windows) that uses another native character set, native system calls have to be wrapped and encapsulated and translation utilities are needed. For these purposes _spimpl_ and _utf8_convert_ objects are provided. _spimpl_ has a wider purpose and has been applied maximally. 

Finally _utc_timestamp_ is provided to support file logging with a consistent timezone treatment.

The source code comments explain these library elements in more detail, and provide links to reference material. 

