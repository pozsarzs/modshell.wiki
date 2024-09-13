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

|command  |main menu            |menu entry                       |button|note                                                      |
|---------|---------------------|---------------------------------|------|----------------------------------------------------------|
|exit     |File                 |Exit                             |yes   |                                                          |
|loadcfg  |Project              |Load configuration               |yes   |with file open dialog                                     |
|savecfg  |Project              |Save configuration               |yes   |with file open dialog                                     |
|         |Project              |Set console colors               |      |with dialog, the 'color' command cannot be used here      |
|set prj  |Project/Project name |Set project name                 |      |with dialog                                               |
|reset prj|Project/Project name |Reset project name               |      |                                                          |
|get prj  |Project/Project name |Show project name                |      |                                                          |
|set dev  |Project/Devices      |Set devices                      |      |with dialog                                               |
|reset dev|Project/Devices      |Reset devices                    |      |delete all settings                                       |
|get dev  |Project/Devices      |Show devices                     |      |show all settings                                         |
|set pro  |Project/Protocols    |Set protocols                    |      |with dialog                                               |
|reset pro|Project/Protocols    |Reset protocols                  |      |delete all settings                                       |
|get pro  |Project/Protocols    |Show protocols                   |      |show all settings                                         |
|set con  |Project/Connections  |Set connections                  |      |with dialog                                               |
|reset con|Project/Connections  |Reset connections                |      |delete all settings                                       |
|get con  |Project/Connections  |Show connections                 |      |show all settings                                         |
|         |Project              |Set console colors               |      |with dialog, the 'color' command cannot be used here      |
|loadreg  |Registers            |Load registers                   |      |with file open dialog                                     |
|savereg  |Registers            |Save registers                   |      |with file open dialog                                     |
|impreg   |Registers            |Import registers                 |      |with file open dialog                                     |
|expreg   |Registers            |Export registers                 |      |with file open dialog                                     |
|dump     |Registers            |Dump registers                   |yes   |with dialog                                               |
|loadscr  |Script               |Load script..                    |yes   |with file open dialog                                     |
|savescr  |Script               |Save script..                    |      |with file open dialog                                     |
|list     |Script               |List script                      |yes   |                                                          |
|         |Script               |Edit script..                    |      |with editor window, the 'edit' command cannot be used here|
|erase    |Script               |Erase script                     |      |                                                          |
|run      |Script               |Run script                       |yes   |                                                          |
|cls      |Operation            |Clear screen                     |yes   |                                                          |
|echo swap|Operation            |Swap echo mode                   |yes   |                                                          |
|readser  |Operation            |Read data from serial port       |      |with dialog                                               |
|writeser |Operation            |Write data to serial port        |      |with dialog                                               |
|read     |Operation            |Read data from remote register(s)|      |with dialog                                               |
|write    |Operation            |Write data to remote register(s) |      |with dialog                                               |
|mbgw     |Operation            |Start gateway mode               |      |with dialog                                               |
|mbsrv    |Operation            |Start client mode                |      |with dialog                                               |
|const    |Operation            |Show all constants               |yes   |                                                          |
|var      |Operation            |Show all variables               |yes   |                                                          |
|ascii dec|Utilities/ASCII table|Decimal                          |      |                                                          |
|ascii hex|Utilities/ASCII table|Hexadecimal                      |      |                                                          |
|date     |Utilities            |Date and time                    |      |                                                          |
|conv     |Utilities            |Number converter                 |yes   |with dialog                                               |
|sercons  |Utilities            |Mini serial console              |      |with dialog                                               |
|varmon   |Utilities            |Variable monitor                 |yes   |with dialog                                               |
|help     |Help                 |Commands                         |yes   |                                                          |
|         |Help                 |Online wiki                      |      |                                                          |
|         |Help                 |Homepage                         |      |                                                          |
|         |Help                 |Github                           |      |                                                          |
|ver      |Help                 |About                            |      |                                                          |








