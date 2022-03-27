# Understand and favour STL containers and algorithms _to unlock the full power of the language_ 

This is one of the key recommendations selected from the guidance literature referenced on the wiki [home page](https://github.com/JackHeeley/App3Dev/wiki). I've chosen to emphasise this specific recommendation with respect to STL because, unlike some other STL topics where you could feasibly "look it up", if you dont give some close attention to this topic, you will fail to recognize opportunities and/or fail to make proper use of one of the most powerful parts of STL. 

Some examples of where, how and points of special interest are supplied in App3Dev, but not really very much. The nature of the code is such that _std::string_, _std::vector_ and _std::map_ are the only containers that are needed. Algorithms consequently aren't used heavily either. 

Refer to _utc_timestamp.hpp_ which shows _erase_ and _std::find_if_ in combination to effect white space trimming.
Also _utf8_convert.hpp_ count_codepoints() shows _std::count_if_ in action to determine the number of printing characters/glyphs in a utf8 string. 

Refer to _utf8_guid.hpp_ for an example of the so-called [erase-remove idiom](https://en.wikipedia.org/wiki/Erase%E2%80%93remove_idiom) used to delete all instances of a set of unwanted characters from a string.

Slightly off topic for this page's title, refer also to file_logger.cpp for example of a RAII way to synchronize and serialize threads using STL (using _std::lockguard_).

These modest examples, only hint at the power that is available in STL, but give a indication that cutting-and-pasting examples to satisfy a pressing need, is only every going to scratch the surface. Invest some training time here and get comfortable with the containers and algorithms provided in STL.