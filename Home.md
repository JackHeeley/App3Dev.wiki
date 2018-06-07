# Welcome to the App3Dev wiki!

This code began as an exercise to orientate with modern cpp, and has matured enough for me to want to share it as _an example_ of what can happen when you try to follow published best practice as it is expressed in contemporary advice. 

By 'contemporary' I really mean C++14/17 here, and by 'advice' I mean that I have used the following sources as guidance:

* Visual C++ in Visual Studio 2015, Microsoft online help 
* Effective Modern C++, Scott Meyers
* Effective STL, Scott Meyers

TODO:

* Apply appropriate _C++core_ guidelines, and learn, by using and assessing current static analyser tools.
* Visual C++ in Visual Studio _**2017**_, Microsoft online help 

I make no great claims about this code, except that I have long history as a c/cpp programmer dating back to the mid eighties. I was motivated to refresh my skills again, when I recognized how much the language and the STL had changed and improved in the last five years. I am _utilitarian_ in my approach, and App3Dev isn't meant to be the worlds best modern C++ example. It could be criticised as simply encasulating a set of legacy c++98 in PIMPLs, but that would be exaggerating to diminish. My hope is that clear readable browsable self-contained and complete examples of contemporary advice (paradigms and idioms) _applied in practice here_ present the new lessons I've recently learned in a way that is instructive and helpful to others.

I will very likely reuse parts of this code as a starting point for other work. I invite you to do likewise if you feel so inclined. The code and comments are terse but adequate. There teaching notes in this wiki and explanation that supplies some details of design rationale that you might otherwise miss.

This explains and evangelizes aspects of "best practice" that I have adopted from the guidance material I used. You can then assess this example and draw your own conclusions.

## Acknowledgments

I wish to prominently acknowledge two snippets of template code as not my original work. One is _**spimple.hpp**_ (unchanged and including license and copyright statements of the author, Andrey Upadyshev) This took my own efforts to code the PIMPL idiom to another level. The other is _**mmf_vector.hpp**_ which provides a custom allocator. This is strongly modelled on _"myalloc.hpp"_ from _The C++ Standard Library - A Tutorial and Reference by Nicolai M. Josuttis 1999._ 

The namespace "fox" (applied to some generic reusable objects) has no significance, and does not imply any link to an employer past or present. This material has all been authored in a private capacity, and is now being made freely available under licence conditions.
