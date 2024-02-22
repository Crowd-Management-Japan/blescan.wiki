This page aims to give an overview of the program structure from a programming point of view.
It is meant for those who want to develop further on this application to get a basic understanding of the different parts.

The normal way to start blescan is by calling `etc/start.sh`. 
This will start the `wrapper/blescan-main.py`, which first checks if blescan is installed completely locall or is connected to a backend.  
Without a backend, the config `blescan/config.ini` is used **every time**.  
However, if a backend exists the config will be updated by making a call to the backend.   
The config will be downloaded to `etc/blescan.conf` which will then be used for blescan.
If the download failed, the latest downloaded config will be used.

## Basic Structure of blescan

The application is split into different parts to create a kind of modular approach.
This makes it possible to enable and disable different functionalities as one likes e.g. use counting and beacon independently, enable/disable xbee.  

The program consists of different threads:
- The **main**-thread, doing bluetooth measurements and processing of the data.
- The **internet**-thread has an infinite loop listening for data to send and sending it when present.
- The **xbee**-thread is similar to the internet loop, but for transmitting xbee data.
- The **LED**-thread manages the LEDs on the board.

### Main-Thread

After the booting process, the main-thread is responsible for the measuring and processing of the bluetooth devices.
Scanning for bluetooth devices yields a list. This list is passed to both modes BleCount and BleBeacon independently.
Both of them have a list of `Storage`s (defined during startup). A `Storage` acts as an interface for whats happening with the data when a mode decides to save the data (depending on the configuration). 
For example, by default the counting functionality saves all detected devices every 10 seconds.  
When that happens, on all storages in the list the methods `save_count(ID, timestamp, rssi_list, close_threshold)` is called by BleCount (and `save_beacon(timestamp, staying_time, manufacturer_data)` by BleBeacon respectively).
This allows different implementation of the storage process and makes it completely independent of the raw calculation.  

The specific time when to call the saving methods are the following:
- `BleCount`: When the specified `delta`-interval has passed. The current time of the last save (currently implemented to be trimmed to full 10 seconds) has to surpass the `delta`-value.  
**Example** (time in mm:ss, `delta` = 10s):  
Last save was at `01:10`. `BleCount` processes scanned devices and checks the time different to the last save.  
At time `01:19` this check results 9 seconds, which is less than `delta`. Do not save.  
Next step after scanning and processing is `01:21`. Difference is 11 seconds, greater than `delta`. Save data with timestamp `01:20`. Last save time is trimmed to `01:20`.

- `BleBeacon`: The Beacon mode saves the data of a specific beacon as soon as it leaves the area.  
**Example** (for simplicity let beacon ids be integers):  
After scanning devices, no beacons present. Don't save.  
Scanning again, beacon `1` is considered present. Don't save.  
After some time beacon `2` is also present. Don't save.  
After some more time, beacon `2` is not present anymore. **Save data about the stay of beacon `2`**.  
After some more time, beacon `1` is also not present anymore. **Save data about the stay of beacon `1`**.

This Diagram shows the rough structure of the main-Thread. 
![diagram main](https://github.com/Crowd-Management-Japan/blescan/assets/45602290/e9a9d0c8-2071-4337-8696-ce5abd2e7c70)


### Internet and XBee

Both the internet- and the xbee-thread are very similar. 
They have methods `start()` and `stop()` for starting and stopping the threads.  
Another public method is `enqueue_message(message)` with wich the given data is put into the queue for transmission.  
In addition the `XBeeController` offers a method `set_message_received_callback(callback)` to register a callback for the receiving mode.  
This callback is set in the `main.py` during setup and just takes the received data and enqueues it to the `InternetController`.

#### Sending Loop
The loop inside the internet- and xbee-thread is also basically the same:
There is a Queue `message_queue`. While the application is running the thread is constantly checking if `message_queue` contains an element.
If this is the case, the element is taken and transmitted (internal `._send_message(message)` call).

#### Integration in the Application
To make the implementation of internet and xbee connection as smooth and modular as possible, there exist `InternetStorage` and `XbeeStorage`. Instances of those are - if enabled in the configuratin - injected to `BleCount`.  
They implement the `save_count(...)`-method in a way that the data from `BleCount` is put in the right format (dictionary with the right keys) and then enqueued to the corresponding Controller.

This diagram shows how the Main-Thread interacts with the Internet-/XBee-Thread. This interaction is completely identical for both transmission variants.
![Diagram of Main-Thread and Internet-/XBee-Thread interaction](https://github.com/Crowd-Management-Japan/blescan/assets/45602290/f69eccd1-03ba-44ba-96a3-f7d4be7f8dcd)


### LED-Thread

The LED-thread is very autonomous and is only responsible for the red and green led on the board. It itself starts a separate thread for each LED.  
In addition to `start()` and `stop()`, like the other threads, it offers the public method `set_state(state, value)` to enable or disable certain states. 
Possible states are stated in the enum `LEDState`.  

#### LED Loop

The internal loop checks for changes in the current state. If there are changes, it checks via `get_green_function(state)` (respectively `get_red_function(state)`) which pattern to use for the green and red LED.