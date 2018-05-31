# Dealing with cross-cutting issues

The dominant factor here is the selection of character-encoding. This has become a issue because a range of options have been deployed, and improved upon over time, with no consensus between vendors or products ever emerging. This leaves developers with multiple choices and a low probability that any single arbitrary choice adopted will match the choice made by another developer or vendor.

We have a problem because apart from characters themselves, strings, exceptions, system errors, logging, operating system calls, and unit testing libraries are all sensitive to character set representations. The language itself provides more than adequate support for any treatment of strings and character sets, but no recommendation that might help secure _**consistent character encoding**_ treatment. If packages or source code from other parties are assembled into your solution they will only match by chance, and its up to you to resolve that problem. 

I considered this issue and settled in my own mind that "UTF-8 everywhere" is a consistent and reasonable character encoding policy, with many advantages. Yes, also on Windows. The one advantage that stands out for C++ programmers is that we can use ASCII en-us zero terminated 'C' strings for string literals, and this is the most comfortable option.

A (Google) search for the term will explain the subtle aspects of "UTF-8 everywhere" if you have not already encountered it. Here I want to point out **_only what you need to know_** to properly exploit this sample.

* "UTF-8 everywhere" approach applies to all of this sample. This means you can forget about character encoding as an issue except in circumstances mentioned below.
* Visual Studio solution or project character-set selection should be kept set to "UNICODE". (this ensures that compile time warnings are raised if you present a windows system call with utf8 by mistake).
* in line with guidance _"use STL containers"_, code should adopt _**std::string**_ as the string type. wstring and wide characters just don't feature here.
* use utf8 encoding as your default character encoding for string literals. In practice this means you normally won't need to do anything special, or even be aware of the issue. If you are programming in Greece with a Greek keyboard, and you need a greek message, you should switch over to US input and type the utf8 sequences into any literal strings in your program.
* Wrap windows system calls (they use unicode). You can wrap individual functions, but more commonly just relax "utf8 everywhere" within the _body_ of PIMPL implementations. Make sure that PIMPL _interfaces_ are always "utf8 everywhere". Look at device.cpp/hpp as an example.
* utf8_convert.hpp contains the character set conversion needed on Windows.
* utf8_assert.hpp wraps the Microsoft Assert class, (and allows UTF8 everywhere unit tests using the standard microsoft test framework).
* exceptions and logging take utf8 encoded string literals.
* unit tests demonstrate utf8 everywhere advantages well. (without utf8 everywhere unit tests often have to do mixed character conversions and in the worse cases its hard to see the test amongst the conversion code)
* there are ways to write utf8 content to files with utf8 filenames. If you should need this, look it up.
