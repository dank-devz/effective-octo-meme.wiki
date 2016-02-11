## Creating a Cross Platform Qt .pro file
[Qt Manual Page](http://doc.qt.io/qt-4.8/qmake-tutorial.html)
reference the manual above but as a quick example:
```
CONFIG += qt debug
HEADERS += hello.h
  SOURCES += hello.cpp
  SOURCES += main.cpp
  win32 {
     SOURCES += hellowin.cpp
    }
  unix {
     SOURCES += hellounix.cpp
  }
```
[Stack Exchange Discussion](http://stackoverflow.com/questions/16231455/how-to-make-the-qt-project-file-pro-platform-dependent)

## Platform Dependant C++ code
Maybe nice if we end up having to use something platform specific within actual code (like timing). See links below but as a quick example...
```
#ifdef _SUNOS
//code
#elseif _LINUX
//code
#elseif _HPUX
//code
#elseif _WIN32
//code
#else
#error OS not supported
#endif
```


[Stack Exchange Discussion](http://stackoverflow.com/questions/6115711/how-do-i-include-different-headers-based-on-my-os)

[List of all predefined variables](https://sourceforge.net/p/predef/wiki/Home/)

