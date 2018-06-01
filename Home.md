# Welcome to the App3Dev wiki!

This code began as an exercise to orientate with modern cpp, and has matured enough for me to want to share it as _an example_ of what can happen when you try to follow published best practice as it is expressed in contemporary advice. 

By 'contemporary' I really mean C++14 here, and by 'advice' I mean that I have used the following sources as guidance:

* Visual C++ in Visual Studio 2015, Microsoft online help 
* Effective Modern C++, Scott Meyers
* Effective STL, Scott Meyers

I make no great claims except that I have long history as a c/cpp programmer dating back to the mid eighties. I was motivated to refresh my skills when I recognized how much the language and the STL had changed and improved in recent years. I'd become a beginner again, but I hope that what I supply here in App3Dev brings together the main lessons I've learned in a way that is instructive and helpful.

I will certainly reuse this code as a base and starting point for other work, and I hope that others will find it to their taste as well. I invite you to reuse App3Dev (ideas or code). The code and comments are terse but adequate. In due course I will add some teaching notes to this wiki and supply some details of design rationale that you might otherwise miss.

This will identify explain and evangelize aspects of "best practice" that I have recognized in the guidance material I used. You can then assess this example and draw your own conclusions.

## Acknowledgments

I wish to prominently acknowledge two snippets of template code as not my original work. One is "spimple.hpp" (unchanged and including license and copyright statements of the author, Andrey Upadyshev) This far surpassed my own efforts to code the PIMPL idiom. The other is mmf_vector.hpp which provides a custom allocator. This is strongly modelled on "myalloc.hpp" from _The C++ Standard Library - A Tutorial and Reference by Nicolai M. Josuttis 1999._ 

The namespace "fox" (applied to some generic reusable objects) has no significance, and does not imply any link to an employer past or present. This material has all been authored in a private capacity, and is now being made freely available under licence conditions.
