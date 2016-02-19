# RIST

**Reno Industrial Scientific Toolkit**

**_PRELIMINARY INFORMATION_**

The Reno Industrial Scientific Toolkit is a test, measurement, and control suite developed independently by Matt Heck and released under the MIT License.  It leverages the Reno Special Applications Library (RSAL) to provide support for a wide range of scientific instruments and industrial test and control devices over a variety of I/O channel types and communications protocols.  Written in C++11 and leveraging the wxWidgets and Boost libraries, including Boost.ASIO, the library is multi-platform, multi-threaded, and provides a native GUI for all supported platforms.  The tool supports linking in additional instrument/device drivers, simulators, and/or emulators without having to rebuild either RSAL or RIST.

RIST provides general-purpose communications channel configuration GUIs, as well as straightforward, general-purpose tabular query/set/reset user interfaces for various measurements, setpoints, alarm envelopes, and control envelopes (soft limits).  Stripchart and other graphing facilities are provided.  Finally, data can be saved to disk in real-time, or loaded from disk and replayed in the program to analyze a previous experiment.

Like RSAL itself, RIST aims to reduce acquisition and calculation errors by strictly enforcing mandatory use of both measurement units and rich timestamp information (both timestamps and resolution/error attributes of the clock) on _all_ data acquired, and allows for complex chaining of base SI units (and others) to denote real-world compound units and allow meaningful computations on measurements with dissimilar units, where possible.

For Windows developers, RIST features solid integration with Visual Studio 2015 (including the Community Edition), using no external build tools, as does RSAL.

For Linux developers, RIST has full integration with Autotools (autoconf, automake, etc.) on Linux, as does RSAL.  When mature, the intent is to provide the package to the Fedora Project, Scientific Linux, Ubuntu, and possibly other distributions, after or as RSAL is accepted for inclusion.

While RIST leverages cutting-edge tools and standards, the code produced by its builds is designed to run on older systems, where necessary.  Materials built with the Windows version require Windows XP or later, though Windows 7 or later is recommended.  Both 32-bit and 64-bit platforms are supported.  Materials built for Linux require a version of gcc-c++ ("g++") with full support for the C++11 standard, and matching tools (linker, etc).

_RSAL is released under the MIT License.  However, your liability is clarified below._

**THE RENO SPECIAL APPLICATIONS LIBRARY (HEREAFTER, "RSAL") CONSISTS OF SOFTWARE SOURCE CODE, DOCUMENTATION, AND OTHER MATERIALS OBTAINABLE THROUGH GITHUB AND OTHER MEANS.  RSAL COMES WITH ABSOLUTELY NO WARRANTY OR BINDING ENDORSEMENT OF FITNESS FOR ANY PURPOSE WHATSOEVER.  BY USING, MISUSING, OR NEGLIGENTLY USING RSAL, DERIVATIVE WORKS BASED ON RSAL, OR ANY OTHER PROGRAMS OR LIBRARIES LINKED TO RSAL (WHETHER OR NOT CHANGED BY YOU OR OTHER PARTIES), OR BY DIRECTING ANY PERSON, COMPANY, OR OTHER ENTITY TO TAKE ANY OF THOSE ACTIONS, YOU ACCEPT ALL DIRECT AND INDIRECT LIABILITY ASSOCIATED WITH THOSE ACTIONS. YOU ALSO ACCEPT SUCH LIABILITY FOR THE FAILURE OF ANY PERSON, COMPANY, OR OTHER ENTITY DESIGNATED BY YOU TO USE SUCH MATERIALS TO DO SO SAFELY AND CORRECTLY, UNLESS THAT PERSON, COMPANY, OR ENTITY HAS ASSUMED THAT LIABILITY IN WRITING.**