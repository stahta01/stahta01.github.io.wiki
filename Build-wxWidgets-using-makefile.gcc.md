This page is a work in progress.
***
Partly based on [wxWidgets Using Makefiles](https://wiki.wxwidgets.org/Using_Makefiles_to_compile_wxWidgets)
and on [wxWidgets_with_MinGW](https://wiki.wxwidgets.org/Compiling_wxWidgets_with_MinGW)

| wxWidgets version | 2.8.12        | 3.0.2  |
| -----------------:|:------------- |:-----  |
| GCC Version       |               |        |  
| 4.7.1             | ???           | CXXFLAGS=-fno-keep-inline-dllexport |
| 4.8.1             | ???           | CXXFLAGS=-fno-keep-inline-dllexport |
| 4.9.2             | ???           | CXXFLAGS=-std=gnu++11 |
| 5.1.0             | ???           | CXXFLAGS=-std=gnu++11 |
| 5.1.0 cont.       |               | CPPFLAGS=-DHAVE_TR1_TYPE_TRAITS |