The ModShell program has a command-line and is also suitable for
running pre-created scripts independently as a command interpreter.

The XModShell program has graphical interface (GUI), which helps to perform
several operations from menu. Command line input remained available to them,
but not always the same as the original solution. Commands are issued from a
menu, but interaction appears on the console, except for the request to
overwrite an existing file. The assignment of hotkeys remains unchanged.

It is important to know that it can run loaded script but can't run
independently as a command interpreter.

**Available functions from menu and with tool buttons.**

|command    |main menu            |menu entry                |button|note                                   |
|:---------:|---------------------|--------------------------|:----:|---------------------------------------|
|exit       |File                 |Exit                      |yes   |                                       |
|loadcfg    |Project              |Load configuration        |yes   |with file open dialog                  |
|savecfg    |Project              |Save configuration        |yes   |with file open dialog                  |
|           |Project              |Set console colors        |      |with dialog                            |
|set prj    |Project/Project name |Set project name          |      |with dialog                            |
|reset prj  |Project/Project name |Reset project name        |      |                                       |
|get prj    |Project/Project name |Show project name         |      |                                       |
|set dev    |Project/Devices      |Set devices               |      |with dialog                            |
|reset dev  |Project/Devices      |Reset devices             |      |delete all settings                    |
|get dev    |Project/Devices      |Show devices              |      |show all settings                      |
|set pro    |Project/Protocols    |Set protocols             |      |with dialog                            |
|reset pro  |Project/Protocols    |Reset protocols           |      |delete all settings                    |
|get pro    |Project/Protocols    |Show protocols            |      |show all settings                      |
|set con    |Project/Connections  |Set connections           |      |with dialog                            |
|reset con  |Project/Connections  |Reset connections         |      |delete all settings                    |
|get con    |Project/Connections  |Show connections          |      |show all settings                      |
|set timeout|Project/Timeout      |Set connection timeout    |      |with dialog                            |
|get timeout|Project/Timeout      |Show connection timeout   |      |show all settings                      |
|           |Project              |Set console colors        |      |with dialog                            |
|loadreg    |Registers            |Load registers            |      |with file open dialog                  |
|savereg    |Registers            |Save registers            |      |with file open dialog                  |
|impreg     |Registers            |Import registers          |      |with file open dialog                  |
|expreg     |Registers            |Export registers          |      |with file open dialog                  |
|dump       |Registers            |Dump registers            |yes   |with dialog                            |
|loadscr    |Script               |Load script..             |yes   |with file open dialog                  |
|savescr    |Script               |Save script..             |      |with file open dialog                  |
|list       |Script               |List script               |yes   |                                       |
|           |Script               |Edit script..             |      |in other window with syntax highlighing|
|erasescr   |Script               |Erase script              |      |                                       |
|run        |Script               |Run script                |yes   |                                       |
|cls        |Operation            |Clear screen              |yes   |                                       |
|echo swap  |Operation            |Swap echo mode            |yes   |                                       |
|const      |Operation            |Show all constants        |yes   |                                       |
|var        |Operation            |Show all variables        |yes   |                                       |
|ascii dec  |Utilities/ASCII table|Decimal                   |      |                                       |
|ascii hex  |Utilities/ASCII table|Hexadecimal               |      |                                       |
|date       |Utilities            |Date and time             |      |                                       |
|conv       |Utilities            |Number converter          |yes   |with dialog                            |
|varmon     |Utilities            |Variable monitor          |yes   |with dialog                            |
|           |Utilities            |Mini serial console       |      |with dialog, in other window           |
|readser    |Utilities            |Read data from serial port|      |with dialog, on other thread           |
|writeser   |Utilities            |Write data to serial port |      |with dialog  on other thread           |
|help       |Help                 |Commands                  |yes   |                                       |
|           |Help                 |Online wiki               |      |                                       |
|           |Help                 |Homepage                  |      |                                       |
|           |Help                 |Github                    |      |                                       |
|ver        |Help                 |About                     |      |                                       |








