# Welcome to the App3Dev wiki!

This code began as an exercise to orientate with modern cpp, and has matured enough for me to want to share it as _an example_ of what can happen when you try to follow published best practice as it is expressed in contemporary advice. 

By 'contemporary' I really mean C++14/17 here, and by 'advice' I mean that I have used the following sources as guidance:

* Visual C++ in Visual Studio 2015/17, Microsoft online help 
* Effective Modern C++, Scott Meyers
* Effective STL, Scott Meyers
* C++core guidelines, Bjarne Stroustrup, Herb Sutter

I make no great claims about this code. My hope is that clear readable browsable self-contained and complete examples of contemporary advice (paradigms and idioms) _applied in practice here_ present the new lessons I've recently learned in a way that is instructive and helpful to others.

I will reuse parts of this code as a starting point for other work. I invite you to use this to fast start your next c++ project. There teaching notes in this wiki, and other explanation. These supply details of design rationale that you might otherwise miss.

This work explains and evangelizes aspects of "best practice" that I have adopted from the guidance material I used. It hasn't (yet) had the benefit of peer review. You can assess what you see here, and draw your own conclusions.

## Acknowledgments

I wish to prominently acknowledge two snippets of template code as not my original work. One is _**spimple.hpp**_ (unchanged and including license and copyright statements of the author, Andrey Upadyshev) This took my own efforts to code the PIMPL idiom to another level. The other is _**mmf_vector.hpp**_ which provides a custom allocator. This is strongly modelled on _"myalloc.hpp"_ from _The C++ Standard Library - A Tutorial and Reference by Nicolai M. Josuttis 1999._
