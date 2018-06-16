# Lessons and examples

To experienced C/C++ programmers: I recommend you **do not underestimate** what it takes to learn modern C++ _on the job_. Don't do it. Train and study away from business pressure. 

There are far too many situations where a difficult to find error will tempt you back to what you already know, rather than working through and understanding the new improved approach. When you first try, the new ways hit you with 'gotchas' and more challenging error messages, or just doesn't work as (you thought was) advertised. This experience, left me struggling for an answer on many occasions, and my capacity to solve my own coding mistakes developed only slowly over many months. 

I hope this work eases _your_ path and helps you start writing modern C++ more quickly than I did. It provides _**worked examples**_ of the main instructions and guidance that we, as _practitioners of the art of C++_, are advised to follow these days.

The rest of this Wiki describes how (and where) this example code demonstrates a response to a particular specific element of instruction or guidance. These come from a set of quality factors that I have personally chosen to emphasise, but mostly from advice given in the reference material identified on [page 1](https://github.com/JackHeeley/App3Dev/wiki ).

These points make up my own selection of the most important factors that affect programming in modern C++. My personal response to each (as given in the code) is not the last word. There is no simple right or wrong way to program in C++. 

C++ Core guidance has been introduced by using static analysers in advisory way, and adjusting code (and coding style) over time. 

_TODO: constructors are declared **noexcept**, but in a few cases this promise is not (and can't be) fully honored within the design constraints. My code doesn't throw explicitly, but initialization list object constructors use methods that can throw in rare situations e.g. resource exhasution. The **noexcept** keyword should be removed from these places._

## Top Quality Factors (from my personal experience)
* Deal with cross-cutting issues
* Structure and Modularity Guidance
* Commenting and Naming Guidance
* Portability and Reusability Guidance
* Testing and Coding Guidance

## Top Language Factors (from external expert advice)
* Use PIMPL pattern/paradigm to encapsulate object implementation
* Use RAII pattern/paradigm to ensure clean up on all return paths
* Favour smart pointers and avoid raw pointers
* Understand and favour STL containers and algorithms _to unlock the full power of the language_
* Adopt C++ Core guidance
