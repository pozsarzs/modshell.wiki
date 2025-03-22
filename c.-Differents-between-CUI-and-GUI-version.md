The ModShell program has a command-line and is also suitable for
running pre-created scripts independently as a command interpreter.

The XModShell program has graphical interface (GUI), which helps to perform
several operations from menu. Command line input remained available to them,
but not always the same as the original solution. Commands are issued from a
menu, but interaction appears on the console, except for the request to
overwrite an existing file. The assignment of hotkeys remains unchanged.

It is important to know that it can run loaded script but can't run
independently as a command interpreter.

**Menu entries with equivalent command**

|main menu            |menu entry                |button|command       |note                                   |
|---------------------|--------------------------|:----:|:------------:|---------------------------------------|
|File                 |Set console colors        |      |              |with dialog                            |
|File                 |Restart                   |      |              |                                       |
|File                 |Exit                      |      |exit          |                                       |
|Project              |Load configuration        |yes   |loadcfg       |with file open dialog                  |
|Project              |Save configuration        |yes   |savecfg       |with file open dialog                  |
|Project/Project name |Set project name          |      |set prj       |with dialog                            |
|Project/Project name |Reset project name        |      |reset prj     |                                       |
|Project/Project name |Show project name         |      |get prj       |                                       |
|Project/Devices      |Set devices               |      |set dev       |with dialog                            |
|Project/Devices      |Reset devices             |      |reset dev     |delete all settings                    |
|Project/Devices      |Show devices              |      |get dev       |show all settings                      |
|Project/Protocols    |Set protocols             |      |set pro       |with dialog                            |
|Project/Protocols    |Reset protocols           |      |reset pro     |delete all settings                    |
|Project/Protocols    |Show protocols            |      |get pro       |show all settings                      |
|Project/Connections  |Set connections           |      |set con       |with dialog                            |
|Project/Connections  |Reset connections         |      |reset con     |delete all settings                    |
|Project/Connections  |Show connections          |      |get con       |show all settings                      |
|Project/Timeout      |Set connection timeout    |      |set timeout   |with dialog                            |
|Project/Timeout      |Show connection timeout   |      |get timeout   |show all settings                      |
|Modbus               |Read discrete inputs      |      |readreg dinp  |with dialog                            |
|Modbus               |Read coils                |      |readreg coil  |with dialog                            |
|Modbus               |Write coils               |      |writereg coil |with dialog                            |
|Modbus               |Read input registers      |      |readreg ireg  |with dialog                            |
|Modbus               |Read holding registers    |      |readreg hreg  |with dialog                            |
|Modbus               |Write holding registers   |      |writereg hreg |with dialog                            |
|Modbus               |Show serial Modbus traffic|      |mbmon         |with dialog                            |
|Registers            |Load registers            |      |loadreg       |with file open dialog                  |
|Registers            |Save registers            |      |savereg       |with file open dialog                  |
|Registers            |Import registers          |      |impreg        |with file open dialog                  |
|Registers            |Export registers          |      |expreg        |with file open dialog                  |
|Registers            |Register table            |      |              |in other window                        |
|Registers            |Dump registers            |yes   |dump          |with dialog                            |
|Script               |Load script..             |yes   |loadscr       |with file open dialog                  |
|Script               |Save script..             |      |savescr       |with file open dialog                  |
|Script               |List script               |yes   |list          |                                       |
|Script               |Edit script..             |      |              |in other window with syntax highlighing|
|Script               |Erase script              |      |erasescr      |                                       |
|Script               |Run script                |yes   |run           |                                       |
|Operation            |Clear screen              |yes   |cls           |                                       |
|Operation            |Swap input methode        |      |inputmeth swap|                                       |
|Operation            |Swap echo methode         |yes   |echometh swap |                                       |
|Operation            |Swap send methode         |      |sendmeth swap |                                       |
|Operation            |Show all constants        |yes   |const         |                                       |
|Operation            |Show all variables        |yes   |var           |                                       |
|Operation            |Show all constants        |yes   |carr          |                                       |
|Operation            |Show all variables        |yes   |varr          |                                       |
|Operation            |Show all macros           |yes   |macro         |                                       |
|Utilities/ASCII table|Decimal                   |      |ascii dec     |                                       |
|Utilities/ASCII table|Hexadecimal               |      |ascii hex     |                                       |
|Utilities            |Date and time             |      |date          |                                       |
|Utilities            |Number converter          |yes   |conv          |with dialog                            |
|Utilities            |Variable monitor          |yes   |varmon        |with dialog                            |
|Utilities            |Mini serial console       |      |              |with dialog, in other window           |
|Utilities            |Read data from serial port|      |serread       |with dialog, on other thread           |
|Utilities            |Write data to serial port |      |serwrit       |with dialog  on other thread           |
|Utilities            |Mini TCP console          |      |              |with dialog, in other window           |
|Utilities            |Read data with TCP        |      |udpwrite      |with dialog, on other thread           |
|Utilities            |Write data with TCP       |      |tcpwrite      |with dialog  on other thread           |
|Utilities            |Mini UDP console          |      |              |with dialog, in other window           |
|Utilities            |Read data with UDP        |      |udpread       |with dialog, on other thread           |
|Utilities            |Write data with UDP       |      |udpwrite      |with dialog  on other thread           |
|Help                 |Help                      |yes   |              |HTML help                              |
|Help                 |Commands                  |yes   |help          |                                       |
|Help                 |Online wiki               |      |              |                                       |
|Help                 |Homepage                  |      |              |                                       |
|Help                 |Github                    |      |              |                                       |
|Help                 |About                     |      |ver           |                                       |
