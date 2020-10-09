The pregenerated dyngen I checked in for Windows (x86 32-bit) was built with Cygwin 1.7 2013/04/21 as archived at
http://ctm.crouchingtigerhiddenfruitbat.org/pub/cygwin/circa/2013/04/21/134005/ (see http://www.crouchingtigerhiddenfruitbat.org/Cygwin/timemachine.html#AHEM for instructions on installing an archived Cygwin release). 

To build the dyngen on Cygwin:

```
cd SheepShaver
make links
cd src/Windows
NO_CONFIGURE=1 ../Unix/autogen.sh
CC='gcc -mwin32' CXX='gcc -mwin32' ./configure --with-gtk=no --enable-jit
make dyngendeps
```

This builds the `dyngen.exe` and runs it on the ops objects, producing the `basic-dyngen-ops.hpp` and `ppc-dyngen-ops.hpp` files in the current directory.