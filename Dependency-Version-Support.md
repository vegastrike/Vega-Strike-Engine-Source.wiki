Vega Strike has a number of directly 3rd party library dependencies. Our general rule is that we will use the version supplied by the OS packaging system one exists or through a packaging system vendor (e.g Chocolate) when it does not. The following table is to help us track the minimum dependency versions we need to support for that.

The left most column should be the platform. Each additional column is a dependency. The cross of the two is the version for dependency that we need to use for that platform:

| OS/Version |  | Boost | OpenGL: Mesa | OpenGL: VND0 | Python | OpenAL | SDL1 | SDL2 | Vorbis | JPEG | PNG | Zlib | FFMPEG | OGRE Mesh | Util lib | Posix Threads |   
+---------------+------------- 
| Debian/10     |        | 
| Debian/11     |
| Debian/12     |
| Ubuntu/18.04  |
| Ubuntu/20.04  |
| Ubuntu/22.04  |
| Mint/20       |
| Mint/21       |
| Fedora/36     |
| Fedora/37     |
| RHEL/8.5      |
| RHEL/8.6      |
| RHEL/9.0      |
| Rocky/8.5     |
| Rocky/8.6     |
| Rocky/9.0     |
| OpenSuSE/15.2 |
| OpenSuSE/15.3 |
| OpenSuSE/15.4 |
| Mac OS/10.13  |
| Mac OS/10.14  |
| Mac OS/10.15  |
| Windows/10    |
| Windows/11    |