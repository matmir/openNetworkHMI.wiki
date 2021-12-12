The project gives the possibility to create web based interfaces that control external device (electronic device or PLC).<br />
You can create a simple alarm system, store process values into the database, call the bash script assigned to the tag and modify the process data of the device.<br />
To create an HMI interface, you need to modify the web part of the project. Modification of the program requires knowledge of html, java script and php/Symfony 4.<br/>

The software includes the following functions:<br/>
* Dashboard - contains information about the running services, threads. From here you can start and stop main service.
* System configuration - configuration of the system (threads polling times, socket connection, system paths and driver configuration).
* User management - add/edit/delete/block users of the system. Users have different ROLES (currently only ADMIN and USER).
* System logs - contains logs from all system components (main program, parser, process updater, tag logger, alarm system, script system and driver).
* System Tags - Tags are used for modifying of the process data. They point to a specific place in the process data of the device.<br />
From here you can add/edit/delete Tags and set their read and write permissions based on user ROLES.<br />
Available Tag types: Bit, Byte, WORD, DWORD, int, Real.
* Tags logger - add/edit/delete Tag logging definitions. Tag values can be stored in the database with following intervals: 100ms, 200ms, 500ms, 1s, Xs and on tag value change. It is also possible to draw a chart from collected data.<br />
The accuracy of the logging system depends on the operating system load and the thread polling time (application is not real time system).
* Alarm system - add/edit/delete alarm definitions. The alarm is triggered when the Tag reaches configured value (true/false, Tag>value, Tag<value, Tag>=value, Tag<=value, Tag=value, Tag!=value). The system can inform the device that alarm is not acknowledged by setting a value in the additional Tag. 
* Script system - add/edit/delete script definitions. The bash script can be started when the configured Tag reaches the binary "true" value. The system can inform the device that script is running by setting a value in the additional Tag.
* Command line tools - tools for modifying device process data and system configuration from linux console.
* Java script objects - objects for reading or modifying device process data thru events of the HTML elements (eg. button onclick event).<br />
Available Tag functions: Get/Set/Reset/Invert Bit, Read/Write Byte, WORD, DWORD, int, Real.<br />

At this moment project contains two connection drivers (application allows you to connect to max. 5 devices simultaneously):<br />
* SHM - Shared Memory based driver for running system together with control program on one machine. Driver contains additional libraries for C and C++ based control program.
* Modbus TCP/RTU - based on [libmodbus](https://libmodbus.org/) library.