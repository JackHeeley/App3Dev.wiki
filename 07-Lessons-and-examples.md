# Lessons and examples

To managers and accountants: Investing in tools is investing in people. Consider the cost of _not_ authorizing purchase of a Visual Studio license. It sends a very strong "you are not worth it" message to your most values professionals. 

To experienced C/C++ programmers: I recommend you **do not underestimate** what it takes to learn modern C++ _on the job_. Don't do it. Train and study away from business pressure. 

There are far too many situations where a difficult to find error will tempt you back to what you already know, rather than working through and understanding the new improved approach. When you first try, the new ways hit you with 'gotchas' and more challenging error messages, or just doesn't work as (you thought was) advertised. This experience, left me struggling for an answer on many occasions, and my capacity to solve my own coding mistakes developed only slowly over many months. 

I hope this work eases _your_ path and helps you start writing modern C++ more quickly than I did. It provides _**worked examples**_ of the main instructions and guidance that we, as _practitioners of the art of C++_, are advised to follow these days.

The rest of this Wiki describes how (and where) this example code demonstrates a response to a particular specific element of instruction or guidance. These come from a set of quality factors that I have personally chosen to emphasise, but mostly from advice given in the reference material identified on [page 1](https://github.com/JackHeeley/App3Dev/wiki ).

These points make up my own selection of the most important factors that affect programming in modern C++. My personal response to each (as given in the code) is not the last word. There is no simple right or wrong way to program in C++. 

C++ Core guidance has been introduced by using static analysers (ruleset Microsoft All Rules) in advisory way, and adjusting code (and coding style) over time. Some warnings have been explicitly supressed with pragmas. These have been assessed and accepted (by me alone, without benefit of peer review).

## Top Quality Factors (from my personal experience)
* [Deal with cross-cutting issues](https://github.com/JackHeeley/App3Dev/wiki/08-Deal-with-cross-cutting-issues)
* [Structure and Modularity Guidance](https://github.com/JackHeeley/App3Dev/wiki/09-Structure-and-modularity)
* [Commenting and Naming Guidance](https://github.com/JackHeeley/App3Dev/wiki/10-Commenting-and-naming)
* [Portability and Reusability Guidance](https://github.com/JackHeeley/App3Dev/wiki/11-Portability-and-reusability)
* Testing and Coding Guidance[Testing and Coding Guidance](https://github.com/JackHeeley/App3Dev/wiki/12-Testing-and-coding)
* [Develop and apply your own quality checklist](https://github.com/JackHeeley/App3Dev/wiki/18-Summary-of-Dos-and-Don'ts)

## Top Language Factors (from external expert advice)
* [Use PIMPL pattern/paradigm to encapsulate object implementation](https://github.com/JackHeeley/App3Dev/wiki/13-PIMPL)
* [Use RAII pattern/paradigm to ensure clean up on all return paths](https://github.com/JackHeeley/App3Dev/wiki/14-RAII)
* [Favour smart pointers and avoid raw pointers](https://github.com/JackHeeley/App3Dev/wiki/15-Smart-and-raw-pointers)
* [Understand and favour STL containers and algorithms _to unlock the full power of the language_](https://github.com/JackHeeley/App3Dev/wiki/16-STL-Containers-and-Algorithms)
* [Adopt C++ Core Guidelines](https://github.com/JackHeeley/App3Dev/wiki/17-C---Core-Guidelines)

### These factors are the subject of the remaining wiki pages