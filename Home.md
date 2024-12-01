This is a utility that can be used on several operating systems, which can
communicate with connected equipment using Modbus/ASCII, Modbus/RTU and
Modbus/TCP protocols. The basic communication protocol of the program is Modbus,
but DCON and HART was also implemented due to communication with other devices.
The range of foreign protocols may be expanded later. The program is designed
for DOS, Windows and Unix-like operating systems.

### Releases
**v0.1-beta1:**  
First user test release.
- `echo` command parameters: off|on|hex|swap -> off|an|hex|swap;
- `exist` command;  
- `chkdevlock`/`rmdevlock` commands (only *nix versions);  
- `color` -> `set color`: sets all default colors (CLI and TUI);  
- `input` command: change data input mode between alphanumerical and hexadecimal;  
- `printcolor`: sets temporary foreground and background colors for `print` command (CLI and TUI);  
- `tcpcons`, `tcpread`, `tcpwrite` commands;  
- `udpcons`, `udpread`, `udpwrite` commands;  
- `sercons`, `tcpcons`, `udpcons` commands: character-by-character input with immediate sending or sending as a string with alphanumerical or hexadecimal input, with or without alphanumerical or hexhexadecimal echo;  
- `serwrite`, `tcpwrite`, `udpwrite` commands: alphanumerical or hexadecimal input, with or without alphanumerical or hexadecimal echo.  
- Main menu for all consoles in GUI version;  
- New menu item in the main menu for quick execution of Modbus R/W commands.  
- New serial baudrates: 150, 300, 600 baud.
- DCON protocol support;  
- HART protocol support;  
- Modbus/TCP communication (Unix-like OS and Windows versions).  
- Support for variable and constant arrays.  
- Modified source code structure of XModshell: The main menu procedures that create a new form at runtime have been moved to files.  
- Syntax highlighter file for applications using GTKSourceView (for example: Builder, Geany, Gedit, Mousepad, Pluma, Scribes);  
- syntax highlighting file for Notepad++ (Windows only);  
- syntax highlighting file for Vim/Neovim.  
- TCP and UPD echo server utilities for testing connectivity.  

**v0.1-alpha3:**  
The next developer test release with the following changes:
- New source code directory structure;
- new commands;
- new predefined constants;
- bug fixes;
- GUI (except DOS).
- Script syntax highlighting file for MCEdit and Nano

**v0.1-alpha2:**  
The next developer test release with the following changes:
- Bug fixes;
- Modbus/ASCII and Modbus/RTU communication;
- handling of constants;
- three predefined constants and
- 28 new command (total: 94).
- Script syntax highlighting file for Micro.

**v0.1-alpha1:**  
This first developer test release is not yet suitable for work, although it is
functional, but it can only communicate via Modbus/ASCII.
 
The purpose of this release is to test the program's construction, operation,
packaging, and package installation in all supported environments. In
addition, the documentation and other files are checked for possible typos and
errors.
