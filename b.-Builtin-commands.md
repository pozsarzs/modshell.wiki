Notes:
  - Register is the local buffer register, and remote register is the register of the connected device.  
  - The '$' sign indicates value of a variable or constant not a direct value.
  - The symbol '[x]' indicates the element number of a variable or constant array.
  - The exit value of the commands is in the '$?' constant.
  - Enclose the string in '"' characters, use '\' before a space, and use '^[' in ANSI sequences.  

<a name="arithmetical-commands"></a>

### Arithmetical commands

* **abs** _$TARGET_ _[$]VALUE_  
  Calculates absolute value _[$]VALUE_ and the result is placed in _$TARGET_.  
* **add** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Adds the two values or variables (_[$]VALUE1_ _[$]VALUE2_)
  and the result is placed in _$TARGET_.
* **avg** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_ [_[$]VALUE3...6_]  
  Calculates average of 2-5 numbers and the result is placed in _$TARGET_.
* **conv** _$TARGET_ _$FROM_|_bin_|_dec_|_hex_|_oct_ _$TO_|_bin_|_dec_|_hex_|_oct_ _[$]VALUE_  
  Converts numbers between binary, decimal, hexadecimal and octal numeral system.
  Result placed in \fI$TARGET\fP variable.
  _VALUE_ must be between 0 and 65535.
* **cos** _$TARGET_ _[$]VALUE_  
  Calculates cosine of _[$]VALUE_ and the result is placed in _$TARGET_.
* **cotan** _$TARGET_ _[$]VALUE_  
  Calculates cotangent of _[$]VALUE_ and the result is placed in _$TARGET_.
* **dec** _$VARIABLE_  
  Decrements _$VARIABLE_ integer.
* **div** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Divide _[$]VALUE1_ by _[$]VALUE2_ and the result is placed in _$TARGET_. (integer division)
* **exp** _$TARGET_ _[$]VALUE_  
  Calculates  natural  exponential of _[$]VALUE_ and the result is placed in _$TARGET_.
* **idiv** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Divides _[$]VALUE1_ by _[$]VALUE2_ and the result is placed in _$TARGET_. (integer division)
* **imod** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Divides _[$]VALUE1_ by _[$]VALUE2_ and the result is placed in _$TARGET_. (modulus division)
* **inc** _$ARIABLE_  
  Increments _$VARIABLE_ integer.
* **ln** _$TARGET_ _[$]VALUE_  
  Calculates natural logarithm of _[$]VALUE_ and the result is placed in _$TARGET_.
* **mul** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Multiply the two two values or variables (_[$]VALUE1_ _[$]VALUE2_)
  and the result is placed in _$TARGET_.
* **mulinv** _$TARGET_ _[$]VALUE_  
  Calculates  multiplicative inverse of _[$]VALUE_ and the result is placed in _$TARGET_.
* **odd** _$TARGET_ _[$]VALUE_  
  Decides whether the integer _[$]VALUE_ is even or odd.
* **pow** _$TARGET_ _[$]BASE_ _[$]EXPONENT_  
  Calculates _[$]EXPONENT_ exponentiation of the _[$]BASE_ and the result is placed in _$TARGET_.
* **pow2** _$TARGET_ _[$]EXPONENT_  
  Calculates _[$]EXPONENT_ exponentiation of two and the result is placed in _$TARGET_.
* **prop** _$TARGET_ _[$]MIN_ _[$]MAX_ _[$]ZERO_ _[$]SPAN_ _[$]VALUE_  
  Propotional value calculation (for example: 4-20 mA current loop and measured value).
* **rnd** _$TARGET_ _[$]VALUE_  
  Makes random integer number between 0 and _[$]VALUE_ and the result is placed in _$TARGET_.
* **round** _$TARGET_ _[$]VALUE_ _[$]DECPLACES_  
  Round value or variable (_[$]VALUE)_ to _[$]DECPLACES_
  decimal places and the result is placed in _$TARGET_.
* **sin** _$TARGET_ _[$]VALUE_  
  Calculates sine of _[$]VALUE_ and the result is placed in _$TARGET_.
* **sqr** _$TARGET_ _[$]VALUE_  
  Calculates square of _[$]VALUE_ and the result is placed in _$TARGET_.
* **sqrt** _$TARGET_ _[$]VALUE_  
  Calculates square root of _[$]VALUE_ and the result is placed in _$TARGET_.
* **sub** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Substract _[$]VALUE2_ from _[$]VALUE1_ and the result is placed in _$TARGET_.
* **swp** _$VARIABLE1_ _$VARIABLE2_  
  Swaps value of the _$VARIABLE1_ and _$VARIABLE2_.  
* **tan** _$TARGET_ _[$]VALUE_  
  Calculates tangent of _[$]VALUE_ and the result is placed in _$TARGET_.

<a name="communication-commands"></a>

### Communication commands

* **copyreg** _con?_ _$REGTYPE_|_dinp_|_coil_ _con?_ _$REGTYPE_|_coil?_ _[$]ADDRESS_ [_[$]COUNT_]  
  Copies logical data between connections (_con?_). Number of connection
  (_con?_) must be between 0-7, register start _ADDRESS_ and the
  _COUNT_ must be between 0-9998.
* **copyreg** _con?_ _$REGTYPE_|_ireg_|_hreg_ _con?_ _$REGTYPE_|_hreg?_ _[$]ADDRESS_ [_[$]COUNT_]  
  Copies numeral data between connections (_con?_). Number of connection
  (_con?_) must be between 0-7, register start _ADDRESS_ and the
  _COUNT_ must be between 0-9998.
* **dcon** _con?_ _$TXARRAY_ _$RXARRAY_  
  Reads or writes data from/to remote device with DCON protocol. The command
  takes the input data from the _$TXARRAY_ array, the output data is placed in
  the _$RXARRAY_. Both arrays can only be variable arrays. If necessary, arrays
  are resized by the command.  

  _$TXARRAY_:

  `[0]  delimiter [$, #, %, @]`  
  `[1]  command`  
  `[2]  input data`  
  `[3]  checksum enable/disable [1/0]`  

  _$RXARRAY_:

  `[0]  delimiter [!, ?, >]`  
  `[1]  command (non used)`  
  `[2]  output data`  
  `[3]  checksum, output data is correct or not [1/0]`  

* **hart** _con?_ _$TXARRAY_ _$RXARRAY_  
  Reads or writes data from/to remote device with HART protocol. The command
  takes the input data from the _$TXARRAY_ array, the output data is placed in
  the _$RXARRAY_. Both arrays can only be variable arrays. If necessary, arrays
  are resized by the command.  
* **mbgw** _con?_ _con?_  
  Start internal Modbus slave/server for remote access own registers.
* **mbconv** _n2a_|_a2n_ _$ARRAY_
  Converts Modbus register type and address to register number. The command takes
  the input data from the _$ARRAY_ array, the output data is placed in the same
  variable array.

  Variables in the array:  

  `[0]  register number`  
  `[1]  register type`  
  `[2]  address`  

  Register number: 1- 9999; 10001-19999; 30001-39999 or 40001-49999. 
  Register type: coil; dinp; ireg; hreg.  
  Address: 0- 9998.  
* **mbmon** [_con?_]  
  Opens a simple serial monitor for decode Modbus/ASCII or RTU telegrams.
  The decoded traffic is saved to the project directory named _mbmon.log_.
  Number of connection (_con?_) must be between 0-7.  
* **mbsrv** _con?_  
  Start  internal  Modbus gateway for access other remote device's registers
  with different communication and/or protocol.
* **readreg** _con?_ _$REGTYPE_|_dinp_|_coil_|_ireg_|_hreg_ _[$]ADDRESS_ [_[$]ICOUNT_]  
  Reads one or more remote registers. Number of connection (_con?_)
  must be between 0-7, register start _ADDRESS_ and the _COUNT_ must be
  between 0-9998.
* **serread** [_dev?_] [_$TARGET_]  
  Reads string from serial device to variable _$TARGET_ or write screen.
  Number of device (_dev?_) must be between 0-7.
* **serwrite** [_dev?_] _$MESSAGE_  
  Writes string to serial device from _$MESSAGE_.
  Number of device (\fIdev?\fP) must be between 0-7.
* **serwrite** [_dev?_] _"MESSAGE"_  
  Writes "MESSAGE" to serial device. Number of device (_dev?_) must be between 0-7.
* **tcpcons** [_dev?_]  
  Opens a simple TCP console. Data traffic is logged to the project directory
  named _console.log_. Number of device (_dev?_) must be between 0-7.
* **tcpread** [_dev?_] [_$TARGET_]  
  Reads string with TCP from network device to variable _$TARGET_ or write screen.
  Number of device (_dev?_) must be between 0-7.
* **tcpwrite** [_dev?_] _$MESSAGE_  
  Writes string with TCP to network device from _$MESSAGE_.
  Number of device (\fIdev?\fP) must be between 0-7.
* **tcpwrite** [_dev?_] _"MESSAGE"_  
  Writes "MESSAGE" with TCP to network device. Number of device (_dev?_) must be
  between 0-7.
* **udpcons** [_dev?_]  
  Opens a simple UDP console. Data traffic is logged to the project directory
  named _console.log_. Number of device (_dev?_) must be between 0-7.
* **udpread** [_dev?_] [_$TARGET_]  
  Reads string with UDP from network device to variable _$TARGET_ or write screen.
  Number of device (_dev?_) must be between 0-7.
* **udpwrite** [_dev?_] _$MESSAGE_  
  Writes string with UDP to network device from _$MESSAGE_.
  Number of device (\fIdev?\fP) must be between 0-7.
* **udpwrite** [_dev?_] _"MESSAGE"_  
  Writes "MESSAGE" with UDP to network device. Number of device (_dev?_) must be
  between 0-7.
* **writereg** _con?_ _$REGTYPE_|_coil_|_hreg_ _[$]ADDRESS_ [_[$]COUNT_]  
  Writes data to one or more remote registers. Number of connection
  (_con?_) must be between 0-7, register start address and the count must be
  between 0-9998.

<a name="configuration-commands"></a>

### Configuration commands

* **get** _dev?_|_pro?_|_con?_|_project_|_timeout_  
  Gets configuration of a device (_dev?_), protocol (_pro?_) or connection
  (_con?_), or gets project name (_project_) or connection timeout (_timeout_).
  ? number must be 0-7.
* **reset** _dev?_|_pro?_|_con?_|_project_  
  Resets configuration of a device (_dev?_), protocol (_pro?_) or connection
  (_con?_), or reset project name (_project_). ? number must be 0-7.
* **set** _dev?_ _net_ _[$]DEVICE_ _[$]IP\_ADDRESS_ _[$]PORT_  
  Sets device (_dev?_) to ethernet (_net_) device. Device number must be
  between 0-7 and port number must be between 0-65535. Address of remote device
  (_IP\_ADDRESS_) must be in a.b.c.d format, with values between 1-255.
  The _DEVICE_ name on DOS is always PACKET, on other systems is the name of the adapter (e.g. eth0,
  nfe0, etc.).  
* **set** _dev?_ _ser_ _[$]DEVICE_ _[$]BAUDRATE_ _[$]DATABIT_ _[$]PARITY_ _[$]STOPBIT_  
  Sets device (_dev?_) to serial (_ser_) device. Device number must be
  between 0-7. The _DEVICE_ name is the name of the adapter (e.g. com1, ttyS0,
  ttyUSB0, ttyAMA0 etc.). _BAUDRATE_ must be: 150, 300, 600, 1200, 2400, 4800, 9600,
  19200, 38400, 57600 or 115200. _DATABIT_ must be 7 or 8, _PARITY_ must be E/N/O
  (even/none/odd). _STOPBIT_ must be 1 or 2.
* **set** _pro?_ _ascii_|_rtu_|_tcp_ _[$]ID_  
  Sets protocol (_pro?_) and Unit ID. Unit ID (_ID_) must be between 1-247.
* **set** _pro?_ _dcon_ _[$]ADDRESS_  
  Sets protocol (_pro?_) to DCON (_dcon_). Address of remote device
  (_ADDRESS_) must be between 1-255.
* **set** _con?_ _dev?_ _pro?_  
  Assigns a device (_dev?_) and a protocol (_pro?_) to a connection
  (_con?_). ? number must be 0-7.
* **set** _color_ _[$]FOREGROUND_ _[$]BACKGROUND_  _[$]RXDTEXT_ _[$]TXDTEXT_ _[$]VARMON_  
  Sets all default colors in CLI and TUI mode.  

  _Colors:_  
    `0: black  4: red         8: darkgray    12: lightred`  
    `1: blue   5: magenta:    9: lightblue   13: lightmagenta`  
    `2: green  6: brown      10: lightgreen  14: yellow`  
    `3: cyan   7: lightgray  11: lightcyan   15: white`  

* **set** _project_ [$]PROJECT_NAME  
  Sets the project name. The name cannot contain spaces or special characters.
  The project directory will also be created with this name.
* **set** _timeout_ [$]TIMEOUT  
  Sets the connection timeout in s.
  This number must be 1-60.

<a name="file-operation-commands"></a>

### File operation commands

The specified parameter does not contain a path, the file will be saved in the
project directory in the user's home directory (on DOS, in project directory
in the program directory).

* **applog** _[$]LOGFILE_ _$TEXT_ _[$]LEVEL_ [_[$]VALUE1_] ... [_[$]VALUE4_]  
  Appends a record to _$LOGFILE_. The record contains timestamp, message level and the
  text. The level can be 0-4: NOTE, MESSAGE, WARNING, ERROR, DEBUG. The text contains
  the level can contain $$1-$4 variables, these can be specified on the command line.
* **applog** _[$]LOGFILE_ _"TEXT\ $$1\ TEXT"_ _[$]LEVEL_ _[[$]VALUE1]_  
  Appends a record to _$LOGFILE_. The record contains timestamp, message level and the
  text. The level can be 0-4: NOTE, MESSAGE, WARNING, ERROR, DEBUG. The text contains
  the level can contain $$1-$4 variables, these can be specified on the command line.
* **exphis** _PATH\_AND\_FILENAME_  
  Exports command line history to a text file.
* **expreg** _PATH\_AND\_FILENAME_ _$REGTYPE_|_dinp_|_coil_|_ireg_|_hreg_ _ADDRESS_ [_COUNT_]  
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

<a name="general-commands"></a>

### General commands
* **arrclear** _ARRAY_  
  Clears content of an array.
* **arrfill** _ARRAY_ _[$]DATA_  
  Fills an array with _[$]DATA_.
* **ascii** [_$NUMSYS_|_dec_|_hex_]  
  Shows ASCII table (0-127 characters) with decimal or hexadecimal numbers.
* **beep**  
  Makes a beep.
* **carr**  
  Prints all defined constant arrays with their size.
* **carr** _ARRAY_  
  Defines new zero size _ARRAY_ constant array.
* **carr** _ARRAY_ _SIZE_  
  Defines new _SIZE_ size _ARRAY_ constant array.
* **cls**  
  Clears screen.
* **const** _CONSTANT_ [_[$]VALUE_]  
  Defines new constant (_CONSTANT_) and assign value (_VALUE_). Use a backslash
  before a space.
* **cron** _rec-num_ _hour_ _minute_  
  Adds new record to crontable. _rec-num_ may be 1-4.
* **cron**  [_-r _rec-num_]  
  Shows all or removes specified record from the crontable. _rec__num_ may be 1-4.
* **datatype** _[$]VALUE_  
  Specifies the type of the value (_[$]VALUE_). The result will be in the exit
  code: 0: string, 1: floating-point value, 1: integer value.  
* **date**  
  Shows system date and time.
* **date** [_$TARGET_]  
  Shows or write into _$TARGET_ variable system date and time.
* **echometh** [_off_|_an_|_hex_]  
  Queries and change local echo method for connection.
  _AN_ means alphanumerical, _hex_ means the hexadecimal representation of the bytes.
* **exit** [_[$]EXIT_CODE_]  
  Exits from program or script.
* **for** _$VARIABLE_ _[$]VALUE1_ **to** _[$]VALUE2_ **do** _COMMAND_  
  Loop iteration. Increments _$VARIABLE_ from _[$]VALUE1_ to  _[$]VALUE2_ and does _COMMAND_.
* **getarrsize** _ARRAY_ _$TARGET_  
  Gets size of an array and placed in _$TARGET_.
* **goto** _[$]LABEL_  
  Jumps to specified label (only in script).
* **help** [_[$]COMMAND_]  
  Shows description or usage of the builtin commands.
* **if** _[$]VALUE1_ _RELATIONAL_SIGN_ _[$]VALUE2_ **then** _COMMAND_  
  Selection statement. _RELATIONAL__SIGN_: < <= = >= > <> for numbers and == for strings.
* **input** _$TARGET_  [_[$]PROMPT_]  
  Shows prompt and reads data from console and and placed in \fI$TARGET\fP.  
* **inputmeth** [_an_|_hex_|_swap_]
  Queries or changes local input method for connection.
  _AN_ means alphanumerical, _hex_ means the hexadecimal representation of the bytes.
* **label** _LABEL_  
  Define label (only in script).
* **let** _$VARIABLE_ _[$]VALUE_  
  Sets value of a variable or constant _$VARIABLE_ to value _[$]VALUE_.
* **let** _$VARIABLE_ _nul_  
  Clear  variable content.
* **macro** _NAME_ _command with parameters_
  Makes one-line macro.
* **pause** [_[$]TIME_]  
  Waits for a keystroke or specified time.
* **pipe** _ARRAY_ _push_|_pop_ _[$]DATA_  
  Uses an variable array as a FIFO storage.  
* **print** _dinp_|_coil_|_ireg_|_hreg_ _[$]ADDRESS_ [_[$]COUNT_] _[-n]_  
  Prints content of the one or more registers. Register start _ADDRESS_ and
  the _COUNT_ must be between 0-9998. The -n parameter does not raise a line
  and the cursor does not return to the beginning of the line.
* **print** _$VARIABLE_ [_-n_]  
  Prints value of the _$VARIABLE_. The -n parameter does not raise a line
  and the cursor does not return to the beginning of the line.
* **print** "_message_" [_-n_]  
  Prints a single line message. The -n parameter does not raise a line
  and the cursor does not return to the beginning of the line.
* **printcolor** _[$]FOREGROUND_|_255_ _[$]BACKGROUND_|_255_
  Sets temporary foreground and background colors for `print` command in CLI and TUI mode.
  Value _255_ sets color to default.  

  _Colors:_  
    `0: black  4: red         8: darkgray    12: lightred`  
    `1: blue   5: magenta:    9: lightblue   13: lightmagenta`  
    `2: green  6: brown      10: lightgreen  14: yellow`  
    `3: cyan   7: lightgray  11: lightcyan   15: white`  

* **runmeth**  
  Gets running method.  

  _Exit code:_  
    `0: simple command line`  
    `1: show useable arguments`  
    `2: show version and build information`  
    `3: full sceen command line`  
    `4: interpreter mode`  
    `5: GUI mode`  

* **sendmeth** [_chr_|_str_|_swap_]
  Queries or changes send method for connection.
  _Chr_ means char-to-char, _str_ means string sending.
* **setarrsize** _ARRAY_ [_[$]SIZE_]  
  Sets size of an array.
* **stack** _ARRAY_ _push_|_pop_ _[$]DATA_  
  Uses an variable array as a LIFO storage.  
* **var**  
  Prints all defined variables with their values.
* **var** _VARIABLE_ [_[$]VALUE_]  
  Defines new variable (_VARIABLE_) and assign value (_VALUE_). Use
  a backslash before a space.
* **varmon** _off_|_on_  
  Enable/disable variable monitor.
* **varmon** _$VARIABLE_ _off_|_on_  
  Enable/disable monitoring of the specified variable.
* **varr**  
  Prints all defined variable arrays with their size.
* **varr** _ARRAY_  
  Defines new zero size _ARRAY_ variable array.
* **varr** _ARRAY_ _SIZE_  
  Defines new _SIZE_ size _ARRAY_ variable array.
* **ver**  
  Shows version and build information of this program.

<a name="logical-commands"></a>

### Logical commands

* **and** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Performs the AND operation between the two values or variables
  (_[$]VALUE1_ _[$]VALUE2_) and the result is placed in
  _$TARGET_.
* **bit** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Returns with the specified bit _[$]VALUE2_ of the _[$]VALUE1_.
* **not** _$TARGET_ _[$]VALUE_  
  Performs the NOT operation on value or variable (_[$]VALUE_)
  and the result is placed in _$TARGET_.
* **or** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Performs the OR operation between the two values or variables
  (_[$]VALUE1_ _[$]VALUE2_) and the result is placed in
  _$TARGET_.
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

<a name="register-handler-commands"></a>

### Register handler commands

* **dump** [_$REGTYPE_|_dinp_|_coil_|_ireg_|_hreg_ _[$]ADDRESS_]  
  Dumps one page register content from _ADDRESS_ in binary/hexadecimal format
  to a table.
* **let** _dinp_|_coil_|_ireg_|_hreg_ _[$]ADDRESS_ _[$]VALUE_  
  Sets value of a register. Register start address must be between 0-9998.
  If register type is discrete input (_dinp_) and coil
  (_coil_), _VALUE_ must be 0/1, l/h or false/true. If it is input register
  (_ireg_) or holding register (_hreg_), _VALUE_ must be 0-65535.
* **let** _$VARIABLE_ _dinp_|_coil_|_ireg_|_hreg_ _[$]ADDRESS_  
  Set value of a variable _$VARIABLE_ from register content. Register start address
  and must be between 0-9998, If register type is discrete input (_dinp_) and coil
  (_coil_), value will be 0/1, if it is input register
  (_ireg_) or holding register (_hreg_), value of the variable will be 0-65535.

<a name="script-operation-commands"></a>

### Script operation commands

* **edit** [_LINE_NUM_]  
  Edits loaded script with line editor.
* **erasescr**  
  Erases script from buffer.
* **list**  
  Lists loaded script.
* **loadscr** _[$]PATH_AND_FILENAME_  
  Loads settings of device, protocol and connection from own format files.
* **run** [_-s_]  
  Runs loaded script. '-s' parameter means step-by-step program execution.
* **savescr** _[$]PATH_AND_FILENAME_  
  Saves loaded script to disc.

<a name="string-handler-commands"></a>

### String handler commands

* **chr** _$TARGET_ _[$]VALUE_  
  Converts byte value (_[$]VALUE_) to char value and the result is  placed  in _$TARGET_.
* **concat** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Concatenates two string and the result is placed in _$TARGET_.
* **length** _$TARGET_ _[$]VALUE_  
  Puts length of the string (_[$]VALUE_) to _$TARGET_.
* **lowcase** _$TARGET_ _[$]VALUE_  
  Converts string (_[$]VALUE_) to lowercase and the result is placed in _$TARGET_.
* **mklrc** _$TARGET_ _[$]STRING_  
  Makes LRC of the _[$]STRING_
* **mkcrc** _$TARGET_ _[$]STRING_  
  Makes CRC of the _[$]STRING_
* **ord** _$TARGET_ _[$]VALUE_  
  Converts char value (_[$]VALUE_) to byte value and the result is  placed  in _$TARGET_.
* **strdel** _$TARGET_ _[$]PLACE_ _[$]COUNT_  
  Delete specified element(s) (_[$]PLACE_ _[$]COUNT_) of the _$TARGET_ variable.
* **strfind** _$TARGET_ _[$]VALUE_  
  Delete specified element (_[$]VALUE_) in the _$TARGET_ variable.
* **strins** _$TARGET_ _[$]PLACE_ _[$]VALUE_  
  Insert specified element (_[$]VALUE_) into the _$TARGET_ variable.
* **stritem** _$TARGET_ _[$]VALUE1_ _[$]VALUE2_  
  Puts specified (_[$]VALUE2_) element of the string (_[$]VALUE1_) to _$TARGET_.
* **strrepl** _$TARGET_ _[$]OLD_ _[$]NEW_  
  Replace specified element (_[$]OLD_) to _[$]NEW_ in the _$TARGET_ variable.
* **upcase** _$TARGET_ _[$]VALUE_  
  Converts  string (_[$]VALUE_) to uppercase and the result is placed in _$TARGET_.

### File and directory management system commands

* **cd**  
  Gets name of the actual directory.
* **cd** [_[$]PATH_AND_DIRECTORYNAME_]  
  Changes actual directory to _[$]PATH_AND_DIRECTORYNAME_.
* **chkdevlock** _[$]DEVICE_
  Check _[$]DEVICE_ device lock file.
* **copy** _[$]PATH_AND_FILENAME_ _[$]NEW_PATH_AND_FILENAME_  
  Copies _[$]PATH_AND_FILENAME_ file to _[$]NEW_PATH_AND_FILENAME_.
* **dir** [_[$]PATH_AND_DIRECTORYNAME_]  
  Lists content of actual or _[$]PATH_AND_DIRECTORYNAME_ directory.
* **del** _[$]PATH_AND_FILENAME_  
  Removes _[$]PATH_AND_FILENAME_ file.
* **exist** _[$]PATH_AND_FILENAME_
  Existence of _[$]PATH_AND_FILENAME_ file or directory.
* **gpioread** _[$]BOOLEAN [$]PORT_  
  Reads a bit from a GPIO port.  
* **gpiowrite** _[$]PORT [$]BOOLEAN_  
  Writes a bit to a GPIO port.  
* **ioread** _[$]BYTE_ _[$]PORT_  
  Reads a byte from an I/O port.  
* **iowrite** _[$]PORT_ _[$]BYTE_
  Writes a byte to an I/O port.  
* **md** _[$]PATH_AND_DIRECTORYNAME_  
  Makes _[$]PATH_AND_DIRECTORYNAME_ directory.
* **rd** _[$]PATH_AND_DIRECTORYNAME_  
  Removes _[$]PATH_AND_DIRECTORYNAME_ directory if empty.
* **ren** _[$]PATH_AND_FILENAME_ _[$]NEW_PATH_AND_FILENAME_  
  Renames a file from _[$]PATH_AND_FILENAME_ to _[$]NEW_PATH_AND_FILENAME_.
* **rmdevlock** _[$]DEVICE_
  Removes _[$]DEVICE_ device lock file.
* **type** _[$]PATH_AND_FILENAME_  
  Lists content of the _[$]PATH_AND_FILENAME_ file.
