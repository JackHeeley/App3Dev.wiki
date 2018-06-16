# Welcome to the App3Dev wiki!

This code is an exercise in orientating with modern c++. It is _an example_ of an experienced C/C++ programmer doing his best to follow 'best practice' as it is currently published. 

By 'modern c++' I really mean C++14/17 here, and by 'best pactice' I mean that I have consulted the following sources as guidance:

* Visual C++ in Visual Studio 2015/17, Microsoft online help 
* Effective Modern C++, Scott Meyers
* Effective STL, Scott Meyers
* C++core guidelines, Bjarne Stroustrup, Herb Sutter

I make no great claims about this code. My hope is that clear readable browsable self-contained and complete examples of current advice (paradigms and idioms) are helpful. The code and explanations in this wiki can save you time getting up to speed, if like myself, you find that you are a bit behind recent developments in C++. 

Whatever you beackground, this solution brings together all the elements you need to get a quick start on a pofessional C++ asssignment using Visual Studio 2017.

To expliot this work, you'll need to know what you are getting (or missing) and at least accept the options and choices I've made. The notes in this wiki, and other explanation in comments and references, supply details of these choices, and provide design rationale and observations that you might otherwise miss.

I do my best to adopt the guidance from the source material I read, but App3Dev is recent work, and and hasn't had the benefit of peer review. You can assess what you see here, and draw your own conclusions.

## Acknowledgments

I wish to prominently acknowledge two pieces of template code as not my original work. One is _**spimple.hpp**_ (unchanged and including license and copyright statements of the author, Andrey Upadyshev) This took my own efforts to code the PIMPL idiom to another level. The other is _**mmf_vector.hpp**_ which provides a custom allocator. This is strongly modelled on _"myalloc.hpp"_ from _The C++ Standard Library - A Tutorial and Reference by Nicolai M. Josuttis 1999._
