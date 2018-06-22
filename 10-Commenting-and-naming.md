# Commenting and naming guidance

_**ExtendedUniversalCppSupport**_ is not the best name ever created for a library, but it is clear from this name what you can expect here. Namely some additional stuff that you won't always need, but that what is supplied here is generally applicable, and can be used by any cpp client code.

I have selected this example particularly because it's a long and ugly name. I'll be happy to change this name and I _know_ there is a better one somewhere, but I want to emphasise that length is not a valid criterion to use to assess a name. 

Only with names of **equal clarity** is the shorter form preferable. I have written this code typing with only _one_ hand to attest to the importance I attach to this point. Recognize the laziness in acronyms and short forms for what it really is. If I still had two good hands, I would still want to make this point.

Clear names and straightforward code expressed in blocks/methods that fit on one-screen or less, make for readable code that needs little in the way of inline comments. This is important because inline comments may or may not be correct when written, but they are manually maintained, or more often _forgotten_, and inevitably **don't** make trustworthy statements about what the code really does at the time you read it.

Finding some fragment of code with your name on it and seeing your original comment describing something very different from what the code now does, or _tries and fails to do_, is an experience you don't want to repeat very often.

Yet still we want to enable colleagues to understand and reuse our work. Code legibility is the primary way to do this and arises from _careful_ naming and short simple units of code. Comment should be used sparingly and where it genuinely adds value. Careful naming needs creative thought and discipline, and when its hardest to find a good name this itself is often an indication of a weakness in concept or encapsulation. I would invite programmers, in their own interest, to set _more value_ by this objective than I typically see today, and spend more time finding good names and refactoring for legibility. 

## Guidance
App3Dev applies the following specific guidance to achieve the general effect described above. 

* Favour readable code that arises from using meaningful names for classes methods members and local data.
* Reserve inline comment to supply _added value_ in special situations (e.g. to reference design guidance, to clarify ambiguity, warn about assumption, to introduce a block of code, to reference design guidance)
* Use intellisense comments to fully document interfaces in *.hpp files
* Use intellisense comments to fully document private methods in *.cpp files
* Decide cost/value of duplicating comments in *.cpp files for public members and methods already described in *.hpp.
* Provide terse block comments for all _files_, _classes_ and for class private _data_ members.

Judge the value for yourself by referring to the code. 

