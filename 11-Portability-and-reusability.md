# Portability and reusability guidance

Objectives can vary significantly. Strategies you adopt need to match your objectives. 

* In this code example we want to supply everything _essential_ to write pure ISO C++20, UTF8-everywhere client code (for Windows).

* We want to supply interfaces to windows implementation of objects _that won't need to change_ if these objects were  reimplemented e.g. to work on another platform that offered similar capabilities.

These are relatively modest goals and I have no plans ever to write, say, a Linux App3Dev, so these points are academic.  

If you code for Windows, and have no plan or requirement for your code to be rehosted on multiple platforms, _but you can't rule out the possibility in future_, then I suggest that if you follow the strategy shown by App3Dev. It won't add cost, and will _ease the impact_ of any future rehosting. 

App3Dev portability and reusability goals are described earlier in more detail. See [03. Basic Support Library](https://github.com/JackHeeley/App3Dev/wiki/03.-BasicUniversalCppSupport)
