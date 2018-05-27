# App3Dev What is it?

App3Dev is the successor to App2Dev, _obviously!_ I developed App2Dev in stages between 1998 and 2005 in cpp98 as a reusable structured way to access windows kernel mode devices from user mode. The App2Dev content evolved to be an interesting set of features built around Windows PnP device (open/close/read/write/ioctl). One of these features supported pipelined hardware DMA directly into a user space memory mapped file. 

App2Dev therefore was for me a reasonably sized, familiar and reliable subject for a challenging modernisation exercise.

## App3Dev is an example of using cpp14 in a real world scenario 

What App3Dev does is really _secondary_ to why it has been written. But to follow the arguments in this wiki you should know what it does and how this is achieved.

### App3Dev is a VisualStudio 2015 project building a command line application

The application makes an ISO 9660 image of any disk found in the system's first dvd/cd-rom drive.

### App3Dev includes dll components and unit tests.

Unit tests exercise and prove the dll components (to a reasonable standard for sample code).


  