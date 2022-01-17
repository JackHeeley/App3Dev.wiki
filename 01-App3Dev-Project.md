# App3Dev What is it?

App3Dev is the successor to App2Dev, _obviously!_ I developed App2Dev in stages between 1998 and 2005 in cpp98 as a reusable structured way to access windows kernel mode devices from user mode. The App2Dev content evolved to be an interesting set of features built around Windows PnP generic device methods (open/close/read/write/ioctl) as offered by the Win32 API. One of these features, built originally for a CANbus monitor, supported pipelined hardware DMA directly into a user space memory mapped file. 

App2Dev therefore was for me a reasonably sized, familiar and reliable subject for a challenging modernisation exercise.

## App3Dev is an example of using modern c++ in a real world scenario.

What App3Dev does is really _secondary_ to why it has been written. But to follow the arguments in this wiki you should know what it does and how this is achieved.

### App3Dev is a VisualStudio 2022 project building a command line application

The application makes a copy of any optical disk media found in the system's first enumerated DVD/CDROM drive. It writes this copy to a file. If the source is an ISO 9660 image, then the file copy will be mountable and burnable in its own right.

App3Dev does this using reads performed directly on the windows kernel CD storage device. This is just to demonstrate layering and encapsulation in device access, which is where app2dev started out. You should note that this design approach ignores the filesystem and system components layered above the storage device, and that this is a design _mistake_ in most situations. However for the purpose of demonstrating how to organize and present device features to user-side code, it does quite well, as the kernel driver is standard, and an internal or attached cd/dvd drive is available on most development systems.

To emphasise again, the _functional objective_ here is not the point of sharing this work. The project, test framework and support dll, are widely reusable, and more generally the work shows some fully worked responses to key items of guidance given in current modern c++ literature.

### App3Dev includes dll components and unit tests.

Decomposition of applications into dll's (or static libraries) is an appropriate way to achieve encapsulation (complexity hiding) and modularity. 

Unit tests exercise and prove the dll components (to a reasonable standard for sample code).

Test driven development requires both of the above to be in place when projects start, and for test cases to expand as the deliverable code is produced.

Setting up Visual Studio projects to attain these goals is sometimes more difficult and time consuming than you might expect. Having a clean working example, as reference, is meant to offer help and encouragement to stick to the task of structuring your solution and test setup _at the very start_.


  