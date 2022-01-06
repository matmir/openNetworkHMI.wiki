System requirements:
* Linux operating system - application tested on Debian 10
* [libmodbus](https://github.com/stephane/libmodbus)
* libmariadb-dev
* [googletest](https://github.com/google/googletest)
* [LAMP](http://www.google.com/search?q=lamp+stack) stack (apache2, php8.1, mariaDB)
* [Composer](https://getcomposer.org/)

Clone repository<br />
`git clone --recursive https://github.com/matmir/openNetworkHMI.git`<br />

Goto openNetworkHMI directory and run install script<br />
`./install.sh`<br />

***

Steps of the installation:
* Compilation of the SHM driver libraries and service application with tests
* Database login/password configuration and creation of the system database
* Creation of the configuration files for the service app and the web app
* Installation of the PHP dependencies by the composer
* Installation and activation of the apache virtual host file and installation of the web application in /var/www<br />
Additionally, you will have to modify your /etc/hosts file - put this line inside the file:<br />
`127.0.0.1 openNetworkHMI.local`
* Configuration of the system (web app paths, service app paths, user scripts paths, socket port)
* Creation and installation of the sudoers permissions file for the web app (application uses scripts to start/stop service that requires root privileges)
* Creation and installation the systemd service file
* Preparation of the test environment for the application (database, paths, configuration files)

***
Open openNetworkHMI.local in your browser. You should see the main page of the system.<br />

If you see errors with permissions problem or apache error 500 - update permissions in openNetworkHMI_web/var/:<br />
`sudo chown -R :www-data /home/onh/openNetworkHMI/openNetworkHMI_web/var/`<br />
`sudo chmod -R g+w /home/onh/openNetworkHMI/openNetworkHMI_web/var/`