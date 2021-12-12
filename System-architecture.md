The project is based on two main components:<br />
* Service application (written in C++) that runs in the background - responsible for connecting with external controller, read/write data from/into it and provide additional functions like data logging, alarm system or script system.
* Web application (written in php, based on Symfony 4 framework) - responsible for managing system functions, interaction with user and communication with service app.<br />

Web application provides to the user HTML page with data received from the service app and dynamic controls containing special functions (read/write Tag values). Communication between the web application and the service application is based on query/response mechanism.<br />

Simple example - some user clicked the HTML button that contains read byte function: web application prepares a query with specific function and sends it to the service application. The service application in connection thread parses the query - reads the byte from the process data and sends a reply to the web app. The web app reads the reply and prints the result to the user.<br />

Below you can find a simplified functional diagram of the application and description of the main elements. <br />
[[images/appDiagram.png]]

The service application contains 3 main objects and 6 or more (depending on the number of connections to the driver) threads.<br />
Main objects:
* Driver Manager - responsible for creating driver objects which are responsible for direct communication with the device. The data from the device are stored in the internal process data object of the driver. Manager is also responsible for creating Process Reader/Writer/Updater objects for threads.
* Thread Manager - responsible for creating threads. Stores additional information about the threads (execution time and exit flags).
* Database Manager - responsible for creating database connection objects for threads.

Additional objects:
* Process updater - responsible for updating internal process data in the driver (copy from the device).
* Process reader - responsible for reading data from process data.
* Process writer - responsible for writing data into process data of the device.
* DB connection - responsible for reading/writing data into the database.

Threads:
* Process updater - cyclically updates the internal process data object of the driver. Each driver has its own Process updater thread.
* Tag logger - cyclically checks defined Tags values, compares them with save conditions and puts them into the Tag logger writer buffer.
* Tag logger writer - cyclically checks Tag buffer and writes Tag values into the database.
* Alarming - cyclically checks defined alarms conditions and triggers alarm in the database and the device.
* Script system - cyclically checks defined Tags values and calls bash script assigned to the Tag.
* Driver polling - cyclically updates its internal process data object. Used to buffer data received from the Modbus driver.
* TCP socket - waits on new connections and manages existing one. Separate thread is created for each new connection.
* TCP connection - reads a query from the Web application, parses it and sends reply.