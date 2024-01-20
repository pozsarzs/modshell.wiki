Notes:
  - register: local buffer register;
  - remote register: register of the connected device;
  - The '$' sign indicates a variable not a direct value.

<a name="general-commands"></a>

### General commands

* **cls**  
  Clears screen.
* **color** _FOREGROUND_ _BACKGROUND_  _RXDTEXT_ _TXDTEXT_
  Sets foreground and background color in full screen mode.

  _Colors:_  
    `0: black  4: red         8: darkgray    12: lightred`  
    `1: blue   5: magenta:    9: lightblue   13: lightmagenta`  
    `2: green  6: brown      10: lightgreen  14: yellow`  
    `3: cyan   7: lightgray  11: lightcyan   15: white`  

* **date**  
  Shows system date and time.
* **echo** [_off_|_on_|_hex_]
  Queries local echo status or enable/disable it for serial connections.
  Hex means the hexadecimal representation of the bytes.
* **exit**  
  Exits from program.
* **help**  
  Shows description or usage of the builtin commands.
* **pause** [_[$]TIME_]
  Waits for a keystroke or specified time.
* **print** _dinp_|_coil_|_ireg_|_hreg_ _[$]ADDRESS_ [_[$]COUNT_] _[-n]_  
  Prints content of the one or more registers. Register start _ADDRESS_ and
  the _COUNT_ must be between 1-9999. The -n parameter does not raise a line
  and the cursor does not return to the beginning of the line.
* **print** _$VARIABLE_  _[-n]_  
  Prints value of the _$VARIABLE_. The -n parameter does not raise a line
  and the cursor does not return to the beginning of the line.
* **print** "_message_" _[-n]_  
  Prints a single line message. The -n parameter does not raise a line
  and the cursor does not return to the beginning of the line.
* **var**  
  Prints all defined variables with their values.
* **var** _VARIABLE_ [_[$]VALUE_]  
  Defines new variable (\fVARIABLE) and assign value (_VALUE_).
  Use a backslash before a space.
* **ver**  
  Shows version and build information of this program.

<a name="logical-commands"></a>

### Logical commands

* **and** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Performs the AND operation between the two values or variables
  (_[$]VALUE1_ _[$]VALUE2_) and the result is placed in
  _$TARGET_.
* **or** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Performs the OR operation between the two values or variables
  (_[$]VALUE1_ _[$]VALUE2_) and the result is placed in
  _$TARGET_.
* **not** _$TARGET_ _[$]VALUE_  
  Performs the NOT operation on value or variable (_[$]VALUE_)
  and the result is placed in _$TARGET_.
* **roll** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_
  Rolls bits of the [$]VALUE1 to the left by position [$]VALUE2 and the
  result is placed in $TARGET.
* **rols** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_
  Rolls bits of the [$]VALUE1 to the right by position [$]VALUE2 and the
  result is placed in $TARGET.
* **shl** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Shifts bits of the _[$]VALUE1_ to the left by position
  _[$]VALUE2_ and the result is placed in _$TARGET_.
* **shr** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Shifts bits of the _[$]VALUE1_ to the right by position
  _[$]VALUE2_ and the result is placed in _$TARGET_.
* **xor** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Performs the XOR operation between the two values or variables
  (_[$]VALUE1_ _[$]VALUE2_) and the result is placed in
  _$TARGET_.

<a name="arithmetical-commands"></a>

### Arithmetical commands

* **add** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_
  Adds the two values or variables (_[$]VALUE1_ _[$]VALUE2_)
  and the result is placed in _$TARGET_.
* **conv** _bin_|_dec_|_hex_|_oct_ _bin_|_dec_|_hex_|_oct_ _[$]VALUE_  
  convert numbers between binary, decimal, hexadecimal and octal numeral system.
  _VALUE_ must be between 0 and 65535
* **cos** _$TARGET_ _[$]VALUE_
  Calculates cosine of _[$]VALUE_ and the result is placed in _$TARGET_.
* **cotan** _$TARGET_ _[$]VALUE_
  Calculates cotangent of _[$]VALUE_ and the result is placed in _$TARGET_.
* **dec** _$TARGET_ _[$]VALUE_
  Decrements _[$]VALUE_ integer and the result is placed in _$TARGET_.
* **div** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Divide _[$]VALUE1_ by _[$]VALUE2_ and the result
  is placed in _$TARGET_. (integer division)
* **exp** _$TARGET_ _[$]VALUE_
  Calculates  natural  exponential of _[$]VALUE_ and the result is placed in _$TARGET_.
* **idiv** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_
  Divides _[$]VALUE1_ by _[$]VALUE2_ and the result is placed in _$TARGET_. (integer division)
* **imod** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_
  Divides _[$]VALUE1_ by _[$]VALUE2_ and the result is placed in _$TARGET_. (modulus division)
* **inc** _$TARGET_ _[$]VALUE_
  Increments _[$]VALUE_ integer and the result is placed in _$TARGET_.
* **ln** _$TARGET_ _[$]VALUE_
  Calculates natural logarithm of _[$]VALUE_ and the result is placed in _$TARGET_.
* **mul** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Multiply the two two values or variables (_[$]VALUE1_ _[$]VALUE2_)
  and the result is placed in _$TARGET_.
* **mulinv** _$TARGET_ _[$]VALUE_
  Calculates  multiplicative inverse of _[$]VALUE_ and the result is placed in _$TARGET_.
* **odd** _$TARGET_ _[$]VALUE_
  Decides whether the integer _[$]VALUE_ is even or odd.
* **round** _$TARGET_ _[$]VALUE_ _[$]DECPLACES_
  Round value or variable (_[$]VALUE)_ to _[$]DECPLACES_
  decimal places and the result is placed in _$TARGET_.
* **rnd** _$TARGET_ _[$]VALUE_
  Makes random integer number between 0 and _[$]VALUE_ and the result is placed in _$TARGET_.
* **sin** _$TARGET_ _[$]VALUE_
  Calculates sine of _[$]VALUE_ and the result is placed in _$TARGET_.
* **sqr** _$TARGET_ _[$]VALUE_
  Calculates square of _[$]VALUE_ and the result is placed in _$TARGET_.
* **sqrt** _$TARGET_ _[$]VALUE_
  Calculates square root of _[$]VALUE_ and the result is placed in _$TARGET_.
* **sub** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Substract _[$]VALUE2_ from _[$]VALUE1_ and the result is placed in _$TARGET_.
* **tan** _$TARGET_ _[$]VALUE_
  Calculates tangent of _[$]VALUE_ and the result is placed in _$TARGET_.

<a name="configuration-commands"></a>

### Configuration commands

* **get** _dev?_|_pro?_|_con?_|_prj_  
  Gets configuration of a device (_dev?_), protocol (_pro?_) or connection
  (_con?_), or get project name (_prj_). ? number must be 0-7.
* **reset** _dev?_|_pro?_|_con?_|_prj_  
  Resets configuration of a device (_dev?_), protocol (_pro?_) or connection
  (_con?_), or reset project name (_prj_). ? number must be 0-7.
* **set** _dev?_ _net_ _[$]DEVICE_ _[$]PORT_  
  Sets device (_dev?_) to ethernet (_net_) device. Device number must be
  between 0-7 and port number must be between 0-65535. The _DEVICE_ name on
  DOS is always PACKET, on other systems is the name of the adapter (e.g. eth0,
  nfe0, etc.).
* **set** _dev?_ _ser_ _[$]DEVICE_ _[$]BAUDRATE_ _[$]DATABIT_ _[$]PARITY_ _[$]STOPBIT_  
  Sets device (_dev?_) to serial (_ser_) device. Device number must be
  between 0-7. The _DEVICE_ name is the name of the adapter (e.g. com1, ttyS0,
  ttyUSB0, ttyAMA0 etc.). _BAUDRATE_ must be: 1200; 2400; 4800; 9600; 19200;
  38400; 57600 or 115200. _DATABIT_ must be 7 or 8, _PARITY_ must be E/N/O
  (even/none/odd). _STOPBIT_ must be 1 or 2.
* **set** _pro?_ _ascii_|_rtu_ _[$]UID_  
  Sets protocol (_pro?_) to Modbus/ASCII (_ascii_) or Modbus/RTU (_rtu_).
  Unit ID (_UID_) must be between 1-247.
* **set** _pro?_ _tcp_ _[$]IP\_ADDRESS_  
  Sets protocol (_pro?_) to Modbus/TCP (_tcp_). Address of remote device
  (_IP\_ADDRESS_) must be in a.b.c.d format, with values between 1-255.
* **set** _con?_ _dev?_ _pro?_  
  Assigns a device (_dev?_) and a protocol (_pro?_) to a connection
  (_con?_). ? number must be 0-7.
* **set** _prj_ [$]PROJECT_NAME  
  Sets the project name. The name cannot contain spaces or special characters.
  The project directory will also be created with this name.

<a name="data-handler-commands"></a>

### Data handler commands

* **dump** [_[dinp|coil|ireg|hreg] ADDRESS_]  
  Dumps one page register content from _ADDRESS_ in binary/hexadecimal format
  to a table.
* **let** _dinp_|_coil_|_ireg_|_hreg_ _[$]ADDRESS_ _[$]VALUE_  
  Sets value of a register. Register start address must be between 1-9999.
  If register type is discrete input (_dinp_) and coil
  (_coil_), _VALUE_ must be 0/1, l/h or false/true. If it is input register
  (_ireg_) or holding register (_hreg_), _VALUE_ must be 0-65535.
* **let** _$VARIABLE_ _[$]VALUE_  
  Sets value of a variable _$VARIABLE_ to value _[$]VALUE_.
* **let** _$VARIABLE_ _dinp_|_coil_|_ireg_|_hreg_ _[$]ADDRESS_  
  Set value of a variable _$VARIABLE_ from register content. Register start address
  and must be between 1-9999, If register type is discrete input (_dinp_) and coil
  (_coil_), value will be 0/1, if it is input register
  (_ireg_) or holding register (_hreg_), value of the variable will be 0-65535.

<a name="communication-commands"></a>

### Communication commands

* **copy** _con?_ _dinp_|_coil_ _con?_ _coil?_ _[$]ADDRESS_ [_[$]COUNT_]  
  Copies logical data between connections (_con?_). Number of connection
  (_con?_) must be between 0-7, register start _ADDRESS_ and the
  _COUNT_ must be between 1-9999.
* **copy** _con?_ _ireg_|_hreg_ _con?_ _hreg?_ _[$]ADDRESS_ [_[$]COUNT_]  
  Copies numeral data between connections (_con?_). Number of connection
  (_con?_) must be between 0-7, register start _ADDRESS_ and the
  _COUNT_ must be between 1-9999.
* **read** _con?_ _dinp_|_coil_|_ireg_|_hreg_ _[$]ADDRESS_ [\f[$]ICOUNT]  
  Reads one or more remote registers. Number of connection (_con?_)
  must be between 0-7, register start _ADDRESS_ and the _COUNT_ must be
  between 1-9999.
* **sercons** [_dev?_]
  Opens a simple serial console. Data traffic is logged to the project directory
  named _console.log_. Number of device (_dev?_) must be between 0-7.
* **serread** [_dev?_] [_$TARGET_]
  Reads string from serial device to variable _$TARGET_ or write screen.
  Number of device (_dev?_) must be between 0-7.
* **serwrite** [_dev?_] _$MESSAGE_
  Writes string to serial device from _$MESSAGE_.
  Number of device (\fIdev?\fP) must be between 0-7.
* **serwrite** [_dev?_] _"MESSAGE"_
  Writes "MESSAGE" to serial device. Number of device (_dev?_) must be between 0-7.
* **write** _con?_ _coil_|_hreg_ _[$]ADDRESS_ [_[$]COUNT_]  
  Writes data to one or more remote registers. Number of connection
  (_con?_) must be between 0-7, register start address and the count must be
  between 1-9999.

<a name="file-operation-commands"></a>

### File operation commands

The specified parameter does not contain a path, the file will be saved in the
project directory in the user's home directory (on DOS, in project directory
in the program directory).

* **exphis** _PATH\_AND\_FILENAME_  
  Exports command line history to a text file.
* **expreg** _PATH\_AND\_FILENAME_ _dinp_|_coil_|_ireg_|_hreg_ _ADDRESS_ [_COUNT_]  
  Exports content of the one or more registers to a text file in CSV, INI
  or XML format. The file format is specified by the destination file extension.
  If the file exists, it will overwrite or append the new data.
* **impreg** _PATH\_AND\_FILENAME_  
  Imports content of the one or more registers from a text file in CSV, INI
  or XML format. The file format is specified by the destination file extension.
* **loadcfg** _PATH\_AND\_FILENAME_  
  Loads settings of device, protocol and connection from own format files.
* **loadreg** _PATH\_AND\_FILENAME_  
  Loads all registers from own format files.
* **savecfg** _PATH\_AND\_FILENAME_  
  Saves settings of device, protocol and connection to four typed files.
* **savereg** _PATH\_AND\_FILENAME_  
  Saves all registers to four typed files.

<a name="script-operation-commands"></a>

### Script operation commands

* **list**  
  Lists loaded script.
* **loadscr** _[$]PATH_AND_FILENAME_  
  Loads settings of device, protocol and connection from own format files.
* **run** _[-s]_  
  Runs loaded script. '-s' parameter means step-by-step program execution.

<a name="string-handler-commands"></a>

### String handler commands

* **chr** _$TARGET_ _[$]VALUE_  
  Converts byte value (_[$]VALUE_) to char value and the result is  placed  in
  $TARGET.
* **length** _$TARGET_ _[$]VALUE_  
  Puts length of the string (_[$]VALUE_) to _$TARGET_.
* **lowcase** _$TARGET_ _[$]VALUE_  
  Converts  string (_[$]VALUE_) to lowercase and the result is placed in _$TARGET_.
* **ord** _$TARGET_ _[$]VALUE_  
  Converts char value (_[$]VALUE_) to byte value and the result is  placed  in _$TARGET_.
* **stritem** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Puts specified (_[$]VALUE2_) element of the string (_[$]VALUE1_) to _$TARGET_.
* **upcase** _$TARGET_ _[$]VALUE_  
  Converts  string (_[$]VALUE_) to uppercase and the result is placed in _$TARGET_.
