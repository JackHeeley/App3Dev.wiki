# Deal with cross-cutting issues
## Use UTF-8 everywhere
The dominant cross-cutting factor is the selection of character-encoding. This factor has emerged over time because a range of options have been deployed, and improved upon, with no 'winner' or consensus between vendors or products ever arising. This leaves developers _spoiled for choice_, and stuck with it.

The C++ language itself provides more than adequate support for any treatment of strings and character sets, but it remains neutral about choices. No recommendation that might help secure _**consistent character encoding**_ treatment is given.  There are pros and cons associated with every choice, and little chance that _anything_ you do, will match the choice made by another developer or vendor. This adds cost to sharing and borrowing code in the community. 

This is not a _little_ problem because _strings_, _exceptions_, _system errors_, _logging_, _operating system calls_, _console output_, and _unit test support_ are all sensitive to character-encoding choice. These are the _**cross-cutting issues**_ referred to in the page title. It means that there are more than half a dozen categories of places that are potentially impacted by character encoding mismatches. 

Currently, if packages or source code from other parties are assembled into your solution they will only match by chance, and its up to each of us to resolve that problem in our own way. Moreover if your own ideas evolve and improve over time you will have a price to pay when reusing your _own_ solutions in future. I suggest it might be worthwhile to think about this in depth and settle on a strategy that at least 'future proofs' your own code. 

When I considered this issue I settled on "UTF-8 everywhere" as a _**good way**_ to mitigate this concern. That's what you see here. I wont preach about it, The cost is low, and the value high, so its a no brainer for me. You can judge the value for yourself by looking at this sample, and I think you will agree that it assists clean and easy (reading and) writing of code at a low cost. There is minimal conversion taking place, and this is encapsulated in specific points in the code that where it is easy to understand the need for conversion. The approach is also _not limiting_ should you need to use non-latin scripts etc.
 
To fully understand the 'rules' that apply, look at [UTF-8 Manifesto](http://utf8everywhere.org/), and skip to _**10. How to do text on windows**_.

Whats missing in the reference above, is that while the _**program**_ is good-to-go, the **_windows console_** still uses windows **code page** to interpret strings that are sent to it. If you are not using ASCII you also have to recofigure _Windows_ (the console output and stream buffering). This is not difficult, and to see how, look at [main.cpp](https://github.com/JackHeeley/App3Dev/blob/master/SampleProgram/Main.cpp) and read the _HINT for non-ascii programmers..._ comment at start of _**main()**_.

## Provide wrapper objects for _exceptions_, _system errors_, _logging_ and _asserts_

This decouples the implementation from the client code, and is a big help for source-level code reuse. You wont have hundreds of lines to revise before you can even assess the suitability of some candidate solution. You can supply a different wrapper object implementation for these four objects - one that matches your environment or project standards or personal taste.

## Avoid naked operating system calls

My default ambition is to write _client code_ in pure ISO C++ 14 or 17, so that business logic source code is _platform neutral_. This nakes it ready to be exploited outside the domain for which it was originally written, hosted and tested. This is a good deal less expensive than writing multi-platform code, but recognizes that re-use opportunities should not be discarded. Nine out of ten cases won't be ported anyway, so unless you know in advance, and target multiple platforms, this ambition is a reasonable one. Portability need not be attained in the fullest sense.

**Platform neutral** source is a modest goal that can be met at modest cost when compared with writing fully portable source or binary. A lower training cost, low initial cost, low (but not zero) porting cost, and some duplicated testing and maintenance _if_ code is ported, is just a prudent form of _practical economy_.

The proportion of project code that can be classified as 'client code' of course varies considerably depending on objectives set. In App3Dev the client code is tiny, just main.cpp, and you could be forgiven for missing the _discipline_ I'm advocating here. That's especially true since there are two TODO comments in main, where I haven't followed my own advice. For emphasis, that advice is:

**Client code should not make direct calls to operating system specific functions, _or include system specific headers_. Instead encapsulate these in an object or objects that expose a _pure ISO C++ 14 or 17 / UTF-8 everywhere_ interface.**

_N.B. Visual studio has compiler setting that can check and enforce pure ISO C++ for parts of your solution. I haven't used these settings in this sample, because the design is not ready in minor ways._
