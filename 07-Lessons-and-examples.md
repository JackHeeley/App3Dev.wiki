# Lessons and examples

I found modern C++ impossible to learn on the job. There are far too many differences where it is all too easy to fall back on what you already know, rather than really research and understand the new improved way. When you try, the new ways hits you with 'gotchas' (if you are lucky) and more challenging error messages, or just doesn't work as (you thought was) advertised. This experience, over months of free time, left me tearing my hair out more than once. If you add a boss or a customer breathing down your neck to this mixture, then book a trip to the happy farm as well.

I hope this project eases _your_ path and helps you start writing modern C++ more quickly than I did. It provides _**worked examples**_ of the main instructions and guidance that we, _practitioners of the art_, are advised to follow.

The rest of this Wiki describes how (and where) this example code demonstrates a response to a particular specific element of instruction or guidance. These comre from a set of quality factors that I have personally chosen to emphasise, but mostly from advice given in the reference material identified on [page 1](https://github.com/JackHeeley/App3Dev/wiki ).

These points make up my own selection of the most important factors that affect programming in modern C++. My personal response to each (as given in the code) is not the last word. There is no simple right or wrong way to program in C++. 

_TODO: C++ Core guidance can be phased-in by using static analysers in advisory way, and adjusting code (and coding style) appropriately over time._

## Top Quality Factors (from my personal experience)
* Dealing with cross-cutting issues
* Structure and Modularity Guidance
* Commenting and Naming Guidance
* Portability and Reusability Guidance
* Testing and Coding Guidance

## Top Language Factors (from external expert advice)
* Use PIMPL pattern/paradigm to encapsulate object implementation
* Use RAII pattern/paradigm to ensure clean up on all return paths
* Favour smart pointers and avoid raw pointers
* Understand and favour STL containers and algorithms _to unlock the full power of the language_
* _TODO: Adopt C++ Core guidance_
