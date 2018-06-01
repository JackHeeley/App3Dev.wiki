# Dealing with cross-cutting issues
## Use UTF-8 everywhere
The dominant factor here is the selection of character-encoding. This has become a issue because a range of options have been deployed, and improved upon over time, with no consensus between vendors or products ever emerging. This leaves developers _spoiled for choice_. There is a low probability that any single arbitrary choice adopted will match the choice made by another developer or vendor. This adds cost to sharing and borrowing code in the community. 

We have this problem because strings, exceptions, system errors, logging, operating system calls, and unit testing libraries are all sensitive to character-encoding choice. The language itself provides more than adequate support for any treatment of strings and character sets, but no recommendation that might help secure _**consistent character encoding**_ treatment. If packages or source code from other parties are assembled into your solution they will only match by chance, and its up to you to resolve that problem. 

I considered this issue and settled on "UTF-8 everywhere" as a consistent and reasonable character encoding policy.
I wont preach about it, The cost is low, and the value high, so its a no brainer for me. You can judge value for yourself by looking at this sample. 

To understand the 'rules' that apply, look at [UTF-8 Manifesto](http://utf8everywhere.org/), and skip to _**10. How to do text on windows**_.

Whats missing in the reference above, is that while the program is good to go, the _windows console_ still uses windows **code page** to interpret strings that are sent to it. If you are not using ASCII you also have to recofigure the console output and stream buffering. See [main.cpp](https://github.com/JackHeeley/App3Dev/blob/master/SampleProgram/Main.cpp) (comment at start of main).


