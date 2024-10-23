<a name="arithmetical-commands"></a>

### Arithmetical commands

* **add** $result 12 13  
  Adds 12 and 13, and the result is placed in $result.
* **conv** $result bin hex 1011000010110100  
  Convert 45236 in binary to hexadecimal, the result placed in $result (B0B4).
* **conv** $result hex dec $i  
  Convert value of the $i in hexadecimal to decimal, result placed in $result.
* **round** $result 12.01023 2  
  Round 12.01023 to decimal places, and the result (12.01) is placed in $result.
* **subs** $result 12 13  
  Substract 13 from 12, and the result is placed in $result.

<a name="communication-commands"></a>

### Communication commands

* **readreg** con0 hreg 100 15  
  Read remote holding registers of the connection #0 from address 100 to 115.
* **readreg** con0 hreg $a 15  
  Read remote holding registers of the connection #0 from address value of the $a to $a+15.
* **writereg** con2 coil 10  
  Write data from to coil address 10 of the connection #2.
* **writereg** con2 coil $c  
  Write data from to coil address value of the $c of the connection #2.
* **copyreg** con0 ireg con2 hreg 210 10  
  Copy input register content of the connection #0 to holding register content of the
  connection #2 from address 210 to 220.
* **copyreg** con0 ireg con2 hreg $a $b  
  Copy input register content of the connection #0 to holding register content of the
  connection #2 from address value of the $a to $a+$b.
* **sercons**  
  Open serial console with requesting device number.
* **sercons** dev0  
  Open serial console with dev0 device.
* **serread** dev0  
  Read string from dev0 device and write to screen.
* **serread** dev0 $target  
  Read string from dev0 device and write to $target variable.
* **serwrite** dev0 "The\ quick\ brown\ fox\ jumps\ over\ the\ lazy\ dog."  
  Write string to dev0 device.
* **serwrite** dev0 "$message"  
  Write string from $message variable to dev0 device.

<a name="configuration-commands"></a>

### Configuration commands

* **get** dev2  
  Get configuration of a device #2.
* **reset** project  
  Reset project name (project name will be 'default').
* **set** dev0 net /dev/enp0s7 502  
  Set device #0 to '/dev/enp0s7' ethernet device with 502 port.
* **set** dev0 net /dev/enp0s7 $P  
  Set device #0 to '/dev/enp0s7' ethernet device with value of the $P port.
* **set** dev1 ser ttyS0 9600 8 N 1  
  Set device #1 to /dev/ttyS0 serial device, with 9600 baud, 8 databits,
  without parity check and 1 stopbit.
* **set** dev1 ser COM1 9600 8 N 1  
  Set device #1 to COM1 serial device, with 9600 baud, 8 databits,
  without parity check and 1 stopbit.
* **set** dev1 ser $p $s $d $p $t  
  Set device #1 to $p serial device, with $s baud, $d databits, $p
  parity check and $t stopbit.
* **set** pro0 ascii 100  
  Set protocol #0 to Modbus/ASCII with 100 unit ID (slave).
* **set** pro2 tcp 192.168.100.2  
  Set protocol #2 to Modbus/TCP with IP address of server.
* **set** con0 dev0 pro2  
  Assigns a device #0 and protocol #2 to connection #0.
* **set** project temp_meter  
  Set the project name to 'temp_meter'.
<a name="file-operation-commands"></a>

### File operation commands
* **applog** $LOGFILE "Measured\ values\ is\ $$1\ V\ and\ $$2\ A." 1 $vl2 $il2
  Adds _2024.2.1. 17:20:36 MESSAGE Measured values is 243 V and 66 A._ line to logfile.
* **exphis** script  
  Export command line history to project directory.
* **expreg** discrete_inputs.csv dinp 100 15  
  Export values of discrete input register from address 100 to 115
  to CSV file.
* **impreg** discrete_inputs.xml  
  Import values from a XML file. The target and range are determined by the
  contents of the file.
* **loadcfg** test1  
  Load settings of device, protocol and connection from project directory.
* **loadreg** /home/username/Desktop/test1  
  Load all registers from other directory.
* **savecfg** test1  
  Save settings of device, protocol and connection to project directory.
* **savereg** /home/username/Desktop/test1  
  Save all registers to other directory.

<a name="general-commands"></a>

### General commands

* **cron** 2 15 *  
  Run the loaded script at the 15th minute of every hour.
* **cron** -r 2  
  Removes 2nd record from the crontable.
* **echo**  
  Query local echo status.
* **echo** on  
  Enable local echo it for serial connections.
* **echo** hex  
  Enable local echo with hexadecimal representation of the bytes.
* **help**  
  Show short description of the useable commands.
* **help** set  
  Show usage of help command.
* **let** $a 10  
  Set $a variable to 10.
* **let** $a $b  
  Set $a variable to value of $b.
* **let** $numbers[11] $i
  Set 12th (0..11) element of the $numbers array to value of $i.
* **pause**  
  Wait for a key press.
* **pause** 5  
  Wait for 5 sec.
* **pause** $time  
  Wait for value of the $time sec.
* **print** $a -n  
  Print value of the $a variable without new line.
* **print** "Hello&nbsp;world!"  
  Print 'Hello world!' message.
* **var** A 12  
  Define $a variable and assign 12 value to it.
* **var** B $a  
  Define $b variable and assign value of the $a.
* **varr** numbers 20  
  Define 20 size numbers array.

<a name="logical-commands"></a>

### Logical commands

* **and** $result 1234 1345  
  Performs AND operation with 1234 and 1345, and the
  result is placed in $result.
* **or** $result 1234 $b  
  Performs OR operation with 1234 and $b, and the
  result is placed in $result.
* **not** $result $a  
  Performs negation on 1234 and the
  result is placed in $result.
* **shr** $result $source $shift  
  Shifts bits of the $source to the left by position
  $shift and the result is placed in $result.

<a name="register-handler-commands"></a>

### Register handler commands

* **dump**  
  Start dump with requesting register type and start address.
* **dump** hreg 1121  
  Start discrete input register dump from address 1121.
* **let** dinp 10 1  
  Set value of the discrete input register address 10 to 1.
* **let** dinp 10 true  
  Set value of the discrete input register address 10 to 1.
* **let** dinp 10 H  
  Set value of the discrete input register address 10 to 1.
* **let** ireg 10 65535  
  Set value of the input register address 10 to 65535.
* **let** ireg $a $b  
  Set value of the input register (address value of the $a) to value of the $b.
* **let** $a ireg 100  
  Set $a to input register address 100.
* **print** ireg 10 10  
  Print value of the input register address 10 to 20.
* **print** ireg $a $b  
  Print value of the input register address value of $a to value of $b.

<a name="script-operation-commands"></a>

### Script operation commands

* **loadscr** /home/username/Desktop/dt510  
  Load dt510 scriptfile other directory.
* **run** -s  
  Run loaded script step-by-step.

<a name="string-handler-commands"></a>

### String handler commands

* **chr** $ch $b  
  Convert byte type value in $b to character and the result is placed in $ch.
* **length** $length "abcdef"  
  Put length of the specified string to $length variable.
* **stritem** $char $name 5  
  Put 5th element of the $name string to $char variable.
* **upcase** $target $title  
  Convert string in title to uppercase and the result is placed in $target.

### System commands
* **type** $LOGFILE  
  List file in $LOGFILE to console.
* **ren** $LOGFILE backup  
  Rename file in $LOGFILE to "backup.bak".
