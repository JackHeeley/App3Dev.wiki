# Use RAII pattern/paradigm to ensure clean up on all return paths

Details of where, how and points of special interest relating to [RAII](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization) are supplied here.

RAII has a strange power to confound all explanation, until you suddenly 'get it'. After that point you wonder what the fuss was about. I found that, because its such trivial code, I stared at the simpler examples looking for the missing meat. I looked at more indirect examples, and wondered if there was a _deeper truth_ that I was missing.

But essentially RAII really only means that objects should own and manage their resources in line with their lifetime. Duuh. I'd add one more rule of guidance to class design so that we have:

   * Allocate resources in constructors
   * _Favour stateless class objects, or at least "always available" methods_
   * Deallocate resources in destructors

What's cool is that as direct consequence of this, objects going out of scope _either at end of execution block or by exception throwing_ just clean themselves up, without any need for additional code to manually track and hard code a special defence.

You will find this guidance applied universally in App3Dev. However pay particular attention to the internal helper class _TrayDoorLock_ in _main.cpp_. Somehow (for me at least) restoring a system device mechanical state on all return paths helped me get over the confusion and doubts I initially harboured about RAII... _If only that were true_! There is a "gotcha" here.

### Notes

RAII is limited by needing an active program thread to unwind destructors. BUT when a process is signalled to stop, its threads are abandoned and give up their resources in a rather more abrupt fashion. This means that RAII can't _always_ be relied upon to restore **system state**. In this case the need to unlock the cdrom tray door, recover the cd, continue full service on this PC, is critical. An RAII approach simplifies unlock, but fails to address all paths. A SIGNAL handler is also needed here, and I've added one accordingly. Let this be a warning about RAII limitations. 

The clue is in the name. RAII isn't meant to manage system state - the concept was _originally_ about resource (de-)allocation. That being said, it has since come to be more generally used as an approach to _do the "right thing"_ in all program paths, recognizing that exceptions might be thrown, either now or _in a later revision_ of code. The example _RAII_preserve_last_error_ that you can find in the file **utf8_convert.cpp** shows how the RAII pattern can be applied as an elegant response to a wider set of problems.

To add a final twist to our story, _cd_rom_device_ also performs a redundant and speculative unlock in its destructor as a failsafe. This is another case of _false_ RAII. It is equally ineffective as a strategy to handle ctrl+c or ctrl+break situations, and since TrayDoorLock was conceived and added, it is also redundant code. I've left this issue open for emphasis.
