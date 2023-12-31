* **modshell.ini**  
  General configuration file in user's directory on Windows or Unix-like system
  or in the settings folder of the program on DOS.
* **scriptfiles**  
  The script file is used for batch execution of ModShell commands. The commands
  must be entered in the same form as if we were working in the built-in command
  line. If the first valuable character (not a space or tab) of a line is a hash,
  then that line is not interpreted. You can find examples in the documents library.
  
  A simple example:
  
  .EX
  #!/usr/local/bin/modshell -r
  # Example script * use of variables
  
  print "Example&nbsp;script&nbsp;-&nbsp;How&nbsp;to&nbsp;use&nbsp;variables?"
  print "--------------------------------------------"
  var a 24
  var b
  var c 
  let $b 2
  
  print "Value&nbsp;of&nbsp;the&nbsp;variable&nbsp;$A:"
    print $a
  print "Value&nbsp;of&nbsp;the&nbsp;variable&nbsp;$B:"
    print $b
  
  add $c $a $b
  
  print "The&nbsp;sum&nbsp;of&nbsp;$A&nbsp;and&nbsp;$B:"
    print $c
  
  print "--------------------------------------------"
  .EE
* ***.DDT**  
  Saved device setting in typed file with seven TDevice type values.
  .EX
  type TDevice = record
         valid: boolean;     // settings validity: false|true
         devtype: byte;      // type of device: 0..1 -&gt; see DEV_TYPE
         device: string[15]; // device: /dev/ttySx, COMx, /dev/eth0 etc.
         port: word;         // ethernet port: 0-65535
         speed: byte;        // serial speed: 0..7 -&gt; see DEV_SPEED
         databit: byte;      // serial databits: 7|8
         parity: byte;       // serial parity: 0..2 -&gt; see DEV_PARITY
         stopbit: byte;      // serial stopbit: 1|2
       end;
  .EE
* ***.PDT**  
  Saved protocol setting in typed file with seven TProtocol type values.
  .EX
  type TProtocol = record
         valid: boolean;        // settings validity: false|true
         prottype: byte;        // type of protocol: 0..2 -&gt; see PROT_TYPE
         ipaddress: string[15]; // IP address in a.b.c.d format
         uid: integer;          // Modbus Unit ID: 1..247
       end;
* ***.CDT**  
  Saved connection setting in typed file with seven TConnection type values.
  .EX
  type TConnection = record
         valid: boolean;        // settings validity: false|true
         dev: byte;             // assigned device: 0..7
         prot: byte;            // assigned protocol: 0..7
       end;
  .EE
* ***.BDT**  
  Saved boolean type register values in typed file with 2x9999 boolean values.
* ***.WDT**  
  Saved word type register values in typed file with 2x9999 word values.
* ***.CSV**  
  Exported boolean or word type register values in CSV text file. Cannot be imported.
  Internal structure:
  .EX
    dinp,1,0
        ...
    dinp,9999,1
    coil,1,0
        ...
    coil,9999,1
    ireg,1,102
        ...
    ireg,9999,33332
    hreg,1,5342
        ...
    hreg,9999,12
  .EE
* ***.INI**  
  Exported register values in INI text file in this structure:
  .EX
    [dinp]
    addr_1=0
      ...
    addr_9999=1
  
    [coil]
    addr_1=0
      ...
    addr_9999=1
  
    [ireg]
    addr_1=102
      ...
    addr_9999=33332
  
    [hreg]
    addr_1=5342
      ...
    addr_9999=12
  .EE
* ***.XML**  
  Exported register values in XML text file in this structure:
  .EX
    &lt;?xml version="1.0" encoding="utf-8"?&gt;
    &lt;xml&gt;
      &lt;dinp&gt;
        &lt;reg addr="1"&gt;0&lt;/reg&gt;
                ...
        &lt;reg addr="9999"&gt;1&lt;/reg&gt;
      &lt;/dinp&gt;
      &lt;coil&gt;
        &lt;reg addr="1"&gt;0&lt;/reg&gt;
                ...
        &lt;reg addr="9999"&gt;1&lt;/reg&gt;
      &lt;/coil&gt;
      &lt;ireg&gt;
        &lt;reg addr="1"&gt;102&lt;/reg&gt;
                ...
        &lt;reg addr="33332"&gt;1&lt;/reg&gt;
      &lt;/ireg&gt;
      &lt;hreg&gt;
        &lt;reg addr="1"&gt;5342&lt;/reg&gt;
                ...
        &lt;reg addr="33332"&gt;12&lt;/reg&gt;
      &lt;/hreg&gt;
    &lt;/xml&gt;
  .EE
