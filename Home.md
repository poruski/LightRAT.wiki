# Instructions
With a netcat listener enabled, start the reverse shell on a remote host. The shell's banner should immediately appear in the netcat window. Each LightRAT shell contains several embedded commands, which are additional functions within the script to assist the user in maintaining and leveraging the shell. To list embedded commands, type help. To display usage information for an embedded command, type the command followed by "usage". Quit the shell with exit, and then ctrl+c to close the netcat listener.

Embedded commands are entered in the format: command arg1=value arg2=value.

## Core Functions
The following functions will appear in every shell in this repository:
* upload: upload files, typically by ftp or http
* download: download files over http
* persist: install payload in autorun location
* portscan: scan for open ports
* filesearch: search system for files
* runelevated: runas / sudo 
* privchecker: enumerate a few possible privilege escalation opportunities

## Available Shells
Several shells have already been designed for this project but not all have been prototyped. Each shell will have a different focus and, with the exception of core functions, will contain different embedded commands. The following will be made available as they are developed:
* InQuisitor: basic LightRAT shell, currently available for windows
* Aggress0r: lateral movement LightRAT shell, currently available for windows
* Sentinel: (coming soon)
* Ascendant: privilege escalation LightRAT shell, currently available for windows
* Voyeur: (coming soon)
