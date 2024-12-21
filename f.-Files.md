* **modshell.ini**  
  General configuration file in user's directory on Windows or Unix-like
  system or in the settings folder of the program on DOS.
* **console.log**
  Serial console traffic.
* **mbmon.log**
  Decoded Modbus telegrams from serial modbus monitor.  
* **scriptfiles[.bat]**  
  The script file is used for batch execution of ModShell commands. The
  commands must be entered in the same form as if we were working in the
  built-in command line. If the first valuable character (not a space or
  tab) of a line is a hash, then that line is not interpreted. You can
  find examples in the documents library.

  A simple example on Unix-like OS:

  `#!/usr/local/bin/modshell -r`  
  `# Example script * use of variables`  
  `print "Example script - How to use variables?"`  
  `print "--------------------------------------------"`  
  `var a 24`  
  `var b`  
  `var c`  
  `let $b 2`  
  `  (...)`  
  `print "The sum of $A and $B:"`  
  `print "--------------------------------------------"`  

  A simple example on DOS and Windows OS:

  `@modshell.exe -r %0`  
  `@goto :eof`  
  `# Example script * use of variables`  
  `print "Example script - How to use variables?"`  
  `print "--------------------------------------------"`  
  `var a 24`  
  `var b`  
  `var c`  
  `let $b 2`  
  `  (...)`  
  `print "The sum of $A and $B:"`  
  `print "--------------------------------------------"`  
  `:eof`  

* ***.DDT**  
  Saved device setting in typed file with seven TDevice type values.

  `type TDevice = record`  
  `       valid: boolean;     // settings validity: false|true`  
  `       devtype: byte;      // type of device: 0..1 -&gt; see DEV_TYPE`  
  `       device: string[15]; // device: /dev/ttySx, COMx, /dev/eth0 etc.`  
  `       port: word;         // ethernet port: 0-65535`  
  `       speed: byte;        // serial speed: 0..7 -&gt; see DEV_SPEED`  
  `       databit: byte;      // serial databits: 7|8`  
  `       parity: byte;       // serial parity: 0..2 -&gt; see DEV_PARITY`  
  `       stopbit: byte;      // serial stopbit: 1|2`  
  `     end;`  

* ***.PDT**  
  Saved protocol setting in typed file with seven TProtocol type values.

  `type TProtocol = record`  
  `       valid: boolean;        // settings validity: false|true`  
  `       prottype: byte;        // type of protocol: 0..2 -&gt; see PROT_TYPE`  
  `       ipaddress: string[15]; // IP address in a.b.c.d format`  
  `       uid: integer;          // Modbus Unit ID: 1..247`  
  `     end;`  

* ***.CDT**  
  Saved connection setting in typed file with seven TConnection type
  values.

  `type TConnection = record`  
  `       valid: boolean;        // settings validity: false|true`  
  `       dev: byte;             // assigned device: 0..7`  
  `       prot: byte;            // assigned protocol: 0..7`  
  `     end;`

* ***.BDT**  
  Saved boolean type register values in typed file with 2x9999 boolean
  values.
* ***.WDT**  
  Saved word type register values in typed file with 2x9999 word values.
* ***.CSV**  
  Exported boolean or word type register values in CSV text file. Cannot
  be imported. Internal structure:

  `dinp,0,0`  
  `    ...`  
  `dinp,9998,1`  
  `coil,0,0`  
  `    ...`  
  `coil,9998,1`  
  `ireg,0,102`  
  `    ...`  
  `ireg,9998,33332`  
  `hreg,0,5342`  
  `    ...`  
  `hreg,9998,12`  

* ***.INI**  
  Exported register values in INI text file in this structure:

  `[dinp]`  
  `addr_0=0`  
  `  ...`  
  `addr_9998=1`  
  ` `  
  `[coil]`  
  `addr_0=0`  
  `  ...`  
  `addr_9998=1`  
  ` `  
  `[ireg]`  
  `addr_0=102`  
  `  ...`  
  `addr_9998=33332`  
  ` `  
  `[hreg]`  
  `addr_0=5342`  
  `  ...`  
  `addr_9998=12`  

* ***.XML**  
  Exported register values in XML text file in this structure:

  `<?xml version="1.0" encoding="utf-8"?>`  
  `  <xml>`  
  `    <dinp>`  
  `      <reg addr="0">0</reg>`  
  `              ...`  
  `      <reg addr="9998">1</reg>`  
  `    </dinp>`  
  `    <coil>`  
  `      <reg addr="0">0</reg>`  
  `              ...`  
  `      <reg addr="9998">1</reg>`  
  `    </coil>`  
  `    <ireg>`  
  `      <reg addr="0">102</reg>`  
  `              ...`  
  `      <reg addr="9998">33332</reg>`  
  `    </ireg>`  
  `    <hreg>`  
  `      <reg addr="0">5342</reg>`  
  `              ...`  
  `      <reg addr="9998">12</reg>`  
  `    </hreg>`  
  `  </xml>`  

