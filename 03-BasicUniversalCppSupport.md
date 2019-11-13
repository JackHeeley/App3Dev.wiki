# Basic Support Library (less is more)
 
Maximizing use of ISO C++17 with STL/gsl is a huge step towards being able to write reasonably portable and reusable applications across a range of platforms and architectures. 
 
Those engaged upon large and truly portable edifices in c++ might also want to consider _**Boost**_. But for many purposes this has an unattractive attendant cost. Boost is huge, needs an even greater training investment to master. Hand deployment and configuration of development tools can lead to divergent tool-chains, and difficult integration issues. Alternatively (with boost _in-repo_) check-in/out times can be heavy, and workrounds can distort the optimal core development process efficiency of a team.
 
All of the difficulties above are disposed of daily by lots of happy boosters everywhere, but unless you are using Boost professionally 24/7, it will be difficult to acquire and keep your skills up to scratch. For small-to-medium projects, rather than going for it all (learning ISO C++14 or 17 STL, gsl _and_ Boost), there is a (slightly) less demanding alternative. 

A _minimum portable support set_, allowing practical ISO C++17 solutions to be built, can be combined with additional _home-grown_ support libraries that target technologies that the solution uses. This _minimum portable support set_ is what the **BasicUniversalCppSupport** dll aims to provide.
 
## Features
Various character encoding 'standards' have been offered to C/C++ programmers at historical points in time and for different platforms and environments. This issue affects all manner of language features. A [cross-cutting concern](https://en.wikipedia.org/wiki/Cross-cutting_concern) of having common ways to process _system error_, _exception message_, and _logging message_ texts has arisen, and is the factor that determines most of the content of this library. This issue has been resolved here using the _utf8 everywhere_ paradigm. The objects _error_context_, _file_logger_, _logger_ and _system_error_ exist because of this need.
 
When applying the utf8 everywhere paradigm on a platform (such as windows) that uses a different native character set, native system calls have to be wrapped and encapsulated and translation utilities are needed. For these purposes _spimpl_ and _utf8_convert_ objects are provided. 

_Spimpl_ has a wider purpose and has been applied widely in this solution to isolate (platform dependent) implementation code from client code, allowing both or either to change independently from the other.

_Utf8_assert_ is supplied so that utf8 everywhere programmers can make use of Microsoft's standard unit test framework.

Finally _utc_timestamp_ is provided to support file logging with a consistent timezone treatment.
 
The source code comments explain these library elements in more detail, and provide links to reference material. 
 
## Limitations
The _file_logger_ provided has no size limit and can grow to consume disk space. Alternate logging strategies, for example to (windows) system application log, have not been provided. A design limit exists in that there is no strategy for client program to configure a (file_)logger to use for its attendant dll's. The code relies instead on throwing from component dll's, and logging from the client code's structured exception handling. This is a limiting strategy, because it would break guidance to throw from constructors and destructors, so that leaves these parts of the code without any logging option. That issue in turn means that any problems with cleanup in component dlls will be difficult to detect/diagnose (in field situations). Logging limitation could be mitigated (e.g. using gsl expects, asserts and ensures to extend development time checking, or writing to stderr etc.) but these mitigations are not applied here either.