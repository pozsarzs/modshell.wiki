This is a utility that can be used on several operating systems, which
can communicate with connected equipment using Modbus/ASCII, Modbus/RTU
and Modbus/TCP protocols. The basic communication protocol of the program
is Modbus, but DCON was also implemented due to communication with other
devices (e.g. ADAM). The range of foreign protocols may be expanded later.
The program is designed for DOS, Windows and Unix-like operating systems.

### Releases
**v0.1-beta1:**  
First user test release will be with the following changes:
 - DCON communication,
 - Modbus/TCP communication (Unix-like OS and Windows versions),
 - `chkdevlock`/`rmdevlock` commands (only *nix versions), 
 - `exist` command,
 - support for variable and constant arrays,
 - syntax highlighting file for Vim/Neovim,
 - syntax highlighting file for Scite.

**v0.1-alpha3:**  
The next release with the following changes:
- New source code directory structure,
- bug fixes,
- 8 new commands in system category (total: 102),
- GUI (FreeBSD, Linux and Windows) and
- Script syntax highlighting file for MCEdit and Nano.

**v0.1-alpha2:**  
The next release with the following changes:
- Bug fixes,
- Modbus/ASCII and Modbus/RTU communication,
- handling of constants,
- three predefined constants and
- 28 new command (total: 94).
- Script syntax highlighting file for Micro.

**v0.1-alpha1:**  
This test release is not yet suitable for work, although it is functional, but
it can only communicate via Modbus/ASCII.
 
The purpose of this release is to test the program's construction, operation,
packaging, and package installation in all supported environments. In
addition, the documentation and other files are checked for possible typos and
errors.
