# Unit test projects
Three unit test projects are supplied, mapping to each of the three runtime projects described earlier. These are
* UnitTestBasicUniversalCppSupport
* UnitTestExtendedUniversalCppSupport
* UnitTestSampleProgram

Each of these provides a(n extensible) test bed to exercise and demonstrate parts of the project under test. Each has some level of coverage of the methods in the runtime components.

## Features
The unit tests make use of a header _utf8_assert.hpp_ which wraps microsoft assert, and allows the utf8 everywhere paradigm to be extended to standard unit tests, built in the othodox way, using the Microsoft unit test framework.

## Limitations
Some tests will fail if the system has no optical media device (or none attached). Some tests may fail if the device doesn't have a motor or a lock mechanism on the tray. If there is a spring mechanism, you may need to close the door by hand after an eject during some test sequences.

Test coverage is _adequate_ (~50-80%) . Some test sequences use eject and load, and that might not be supported on every CDROM device. After eject/load the system can decide data is stale and may not be quick to trust the 'swapped' media content. Depending on test sequence this may stress a subsequent test. Most sensitive tests attempt waits and retries, but this might not be good enough on all systems. All tests should pass if run individually. Run all tests, and then re-run failed tests before you draw a final conclusion.

Some (read image) tests have been commented out so that tests can be run quickly and frequently. Before check-in I also run the sample program, and mount and inspect the image file it makes. I do this and run all unit tests for all 4 build configurations (release and debug, x86 and x64).

Be aware that using mount to inspect the image file, only works for certain CDROM formats. Other formats will be reported as 'corrupt' ISO 9660 images. This doesn't indicate that the file was not read correctly.
