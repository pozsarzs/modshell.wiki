FreePascal compiler is required to compile the program. On DOS and
Windows operating systems, FreePascal's BIN directory contains the
compiler and additional necessary utilities (make, rstconv), so this
directory must be included in the PATH.

### On Unix-like systems

  `Build:      $ ./configure [cui=no] [gui=no] [util=no] [stagedir=...]`  
  `            $ make`  
  `Install:    $ sudo make install`  
  `Remove:     $ sudo make uninstall`  

### On Windows

  `Build:      > cd source`  
  `            > buildw??.bat [/nocui] [/nogui] [/noutil]`  

### On DOS

  `Build:      > cd source`  
  `            > builddos`  
