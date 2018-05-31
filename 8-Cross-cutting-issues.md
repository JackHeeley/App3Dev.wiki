# Dealing with cross-cutting issues

The dominant factor here is the selection of character-encoding. This has become a issue because a range of options have been deployed, and improved upon over time, with no consensus between vendors or products ever emerging. This leaves developers with multiple choices and a low probability that any single arbitrary choice adopted will match the choice made by another developer or vendor.

We have a problem because apart from characters themselves, strings, structured exception handling, logging, operating system calls, and unit testing libraries are all sensitive to character set representations. The language itself provides more than adequate support for any treatment of strings and character sets, but no recommendation that might help secure consistent character encoding treatment. If packages or source code from other parties are assembled into your solution they will only match by chance, and its up to you to resolve that

I considered this issue and settled in my own mind that "UTF8 everywhere" is a consistent and reasonable character encoding policy, with many advantages. Yes, on Windows. The one advantage that stands out for C++ programmers is that we can use ASCII en-us zero terminated 'C' strings for string literals, and this is the most comfortable option.

A (Google) search for the term will explain the subtle aspects of this approach if you have not already encountered it. Here I want to point out **_only what you need to know_** to properly exploit this sample.

* Visual Studio solution or project character-set selection should be kept set to "UNICODE". (this ensures that compile time warnings are raised if you present a windows system call with utf8 by mistake).
* use utf8 encoding as your default character encoding. You will have to wrap windows system calls. Do this either individually, or more commonly just relax "utf8 everywhere" within the _body_ of PIMPL implementations. Make sure that PIMPL _interfaces_ are always "utf8 everywhere".
* utf8_convert.hpp contains the character set conversion needed on windows.
* utf8_assert.hpp wraps the Microsoft Assert class, (allows UTF8 everywhere unit tests within the standard test framework)
* exceptions and logging take utf8 encoded strings
* unit tests demonstrate utf8 everywhere advantages well. (without utf8 everywhere unit tests often have to do mixed character conversions and in the worse cases its hard to see the test amongst the conversion code)
* there are ways to write utf8 content to files with utf8 filenames. If you should need this, look it up.
