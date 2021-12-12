# piESocket
Remotely controlled electric sockets.<br />
The goal of the project was to create remotely controlled electric sockets with web based control interface.<br />
The project is based on Raspberry Pi 3 and modified electric distribution box.<br />
[[images/piESocket1.jpg]]
[[images/piESocket2.jpg]]

The control application and the openNetworkHMI system were installed on Raspberry. The system was configured to work with the SHM driver.<br />
Main page of the application:<br />
[[images/mainScreen.png]]

On the main page there are 4 graphics representing electric sockets. The green socket indicates that the socket is on and the red one - socket is off. Socket states are updated in the background automatically every 1s (system uses [ajax](http://www.google.com/search?q=javascript+ajax) technology).<br />
To change the state of the socket user need to click on the socket image - control program will invert the state of the relay inside the electric distribution box (switch on/off electric socket).<br />
If the user changes the state of the socket too fast (5s protection), the socket will be blocked and the alarm message will appear. Socket will be blocked until user does not acknowledge alarm.<br />

When the administrator logs into the application, additional options will appear on the main screen:<br />
[[images/mainScreen2.png]]

Lock button - after activation, nobody will be able to change the state of the selected socket until administrator unlocks it.<br />

Example of the application on mobile browser (two unused sockets are hidden):<br />
[[images/piESocketPhone.jpg]]


***
Icons used in the project was downloaded from [iconfinder.com](https://www.iconfinder.com/)<br />
[Electric socket](https://www.iconfinder.com/icons/2400546/connector_electric_energy_plug_power_socket_two_pin_icon) 
[Alarm](https://www.iconfinder.com/icons/118940/dialog_warning_icon) 
[Blocked](https://www.iconfinder.com/icons/32429/abort_alert_attention_ban_block_blocked_cancel_control_hand_locked_restrictive_stop_terminate_warning_icon) 
[Busy](https://www.iconfinder.com/icons/83242/busy_icon) 
[On](https://www.iconfinder.com/icons/10215/on_power_icon) 
[Off](https://www.iconfinder.com/icons/10214/off_on_power_icon)