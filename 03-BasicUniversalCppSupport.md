# Basic Support Library (less is more)
 
Maximizing use of ISO C++17 with STL/gsl is a huge step towards being able to write reasonably portable and reusable applications across a range of platforms and architectures. 
 
Those engaged upon large and truly portable edifices in c++ might also want to consider _**Boost**_. But for many purposes this has an unattractive attendant cost. Boost is huge, needs an even greater training investment to master. Hand deployment and configuration of development tools can lead to divergent tool-chains, and difficult integration issues. Alternatively (with boost _in-repo_) check-in/out times can be heavy, and workrounds can distort the optimal core development process efficiency of a team.
 
All of the difficulties above are disposed of daily by lots of happy boosters everywhere, but unless you are using Boost professionally 24/7, it will be difficult to acquire and keep your skills up to scratch. For small-to-medium projects, rather than going for it all (learning ISO C++17 STL, gsl _and_ Boost), there is a (slightly) less demanding alternative. 

A _minimum portable support set_, allowing practical ISO C++17 solutions to be built, can be combined with additional _home-grown_ support libraries that target technologies that the solution uses. This _minimum portable support set_ is what the **BasicUniversalCppSupport** dll aims to provide.
 
## Features
Various character encoding 'standards' have been offered to C/C++ programmers at historical points in time and for different platforms and environments. This issue affects all manner of language features. A [cross-cutting concern](https://en.wikipedia.org/wiki/Cross-cutting_concern) of having common ways to process _system error_, _exception message_, and _logging message_ texts has arisen, and is the factor that determines most of the content of this library. This issue has been resolved here using the _utf8 everywhere_ paradigm. The objects _error_context_, _logger_factory_, _file_logger_, _null_logger_, _logger_interface_ and _system_error_ exist because of this need.
 
When applying the utf8 everywhere paradigm on a platform (such as windows) that uses a different native character set, native system calls have to be wrapped and encapsulated and translation utilities are needed. For these purposes _spimpl_ and _utf8_convert_ objects are provided. 

_Spimpl_ has a wider purpose and has been applied widely in this solution to isolate (platform dependent) implementation code from client code, allowing both or either to change independently from the other.

_Utf8_assert_ is supplied so that utf8 everywhere programmers can make use of Microsoft's standard unit test framework.

Finally _utc_timestamp_ is provided to support file logging with a consistent timezone treatment.
 
The source code comments explain these library elements in more detail, and provide links to reference material. 
 
## Limitations
The _file_logger_ provided has no size limit and can grow to consume disk space. Alternate logging strategies, for example to (windows) system application log, have not been provided. 
 
## Improvements
A significant design limitation existed earlier, in that no strategy was initially provided for client program to configure a logger (for the program _and_ its attendant dll's to use). Earlier dll code was limited instead to throwing from component dll's, with logging only and exclusively occurring in the client code's structured exception handling. This is a limiting strategy, because it breaks guidance to throw from constructors and destructors, and that leaves these parts of the code without any logging option at all. That issue in turn means that any problems with cleanup in component dlls would be difficult to detect/diagnose (in field situations). This early logging limitation could be mitigated (e.g. using gsl expects, asserts and ensures to extend the 'development-time' checks, or writing to stderr etc.) but these mitigations were initially not applied either.

Current versions of App3Dev fully address this problem using the [factory](https://en.wikipedia.org/wiki/Factory_method_pattern) design pattern and an interface[Interface](http://best-practice-software-engineering.ifs.tuwien.ac.at/patterns/interface.html) to provide a _logger_factory_ and an extendable set of concrete loggers (_file_logger_, and _null_logger_) presenting a common _logger_interface_ to client code. 

Logging implementation details are hidden behind the logger macro CREATE_LOGGER which assigns a logger for the program, and macros LOG_ERROR, LOG_WARNING etc. which use the pre-assigned logger, all with convenient parameter frames. These logger macros are available for use by all components (main program and dll's) and by all threads, and are designed to optimize efficiently when logging is disabled (by the filtering options provided). Logging falls back to using _null_logger_ in the event that no logger was assigned, or to emitting the logger text on std::cerr if logging was attempted but failed. Now potential constructor and destructor issues, can be logged (see _cd_rom_device_ for an example).





