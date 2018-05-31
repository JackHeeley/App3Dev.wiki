# Dealing with cross-cutting issues

The dominant factor here is the selection of character-encoding. This has become a issue because a range of options have been deployed, and improved upon over time, with no consensus between vendors or products ever emerging. This leaves developers with multiple choices and a low probability that any single arbitrary choice adopted will match the choice made by another developer or vendor.

We have a problem because apart from characters themselves, strings, structured exception handling, logging, operating system calls, and unit testing libraries are all sensitive to character set representations. The language itself provides more than adequate support for any treatment of strings and character sets, but no recommendation that might help secure consistent character encoding treatment. If packages or source code from other parties are assembled into your solution they will only match by chance, and its up to you to resolve that

I considered this issue and settled in my own mind that "UTF8 everywhere" is a consistent and reasonable character encoding policy, with many advantages. The one advantage that stands out for C++ programmers is that we can use ASCII en-us zero terminated 'C' strings for our string literals, and this is the most comfortable option.

A (Google) search for the term will explain the subtle aspects of this approach if you have not already encountered it. Here I want to point out **_only what you need to know_** to properly exploit this sample.

* to be continued
