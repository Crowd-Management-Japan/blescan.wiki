## Configuration
blescan offers an easy possibility to configure the program.
As program argument you can pass a config-file, which will be read at startup:  
`$ python blescan/main.py [path_to_config]`.  
Values that are not present inside this file will be filled with default values in `blescan/config.py`.

Note: To make this process even easier with multiple devices, one of the main purposes of the blescan-backend is to generate configs that will be automatically downloaded when a raspberry boots with an internet connection. 
For more information on this, look up the wiki of blescan-backend and the section for blescan-wrapper.    
This page is about the meaning and impact of configuration parameters.

## blescan config file

A default config file can be found in `blescan/config.ini`.  
This file should contain all variables with a short explanation and example values.

The configuration is split into the parts:
- `user` for general configuration
- `counting` for setting parameters refering to the counting functionality
- `zigbee` containing settings for xbee devices
- `beacon` for setting parameters for the beacon functionality
- `storage paths` for metainformation of storage used for saving counting and beacon data

### USER

- `devID` (int): This is the id of this device. Used for storing data aswell as sending it to the backend. Can be any integer value.
- `last_updated` (int): This value is solely for checking if a new config from the backend is available. If the backend responds with a higher value, a new config will be downloaded. The value is a unix timestamp
- `location`(float, float): Contains two by comma (`,`) separated float values representing latitude and longitude. If not present or set to a single 0, the location will be `null`, `null`

### COUNTING

- `rssi_threshold` (int): If devices are scanned that have a lower rssi-value than this threshold specifies, they will be *completely* ignored.  
The default value is `-100`, as this is the lowest possible rssi-value and will thus not result in any filtering.
- `rssi_close_threshold` (int): In addition to just counting, there is a second threshold above which devices are seen as "close". Changing this value will not change any other calculation.   
The default value is equal to `rssi_threshold` to basically ignore this feature.
- `delta` (int): Defines the timedelta of saving counting data. Currently no other value then `10` makes sense, because the timestamps are cut to full 10 seconds. Using any other value would result in double entries for the same timestamps. The idea was to offer a possibility to change the frequency of saving counting data.  
Default value is `10`.
- `storage` (list(string)): Give a list of storages where the csv files should be saved locally. Allowed values are the keys specified in the `STORAGE PATHS` section. This saves typing and makes it easier reusable for the beacon functionality.  
Default value is empty, which means no data is saved to the sd card.
- `internet_for_counting` (int): If there is an internet connection, try to send data to a website (e.g. a running blescan-backend). If the value is not `1`, this will be disabled.   
Default value is `1`.
- `url` (string): The url to send the data to. Only needed if `internet_for_counting` is enabled.  
Default value is None.

### ZIGBEE

- `use_zigbee` (int): If set to `1` the xbee functionality will be used.  
Default is `0`.
- `port` (string): specify the port to use for the xbee module. This can either be the specific port (e.g. `/dev/ttyUSB0`) or `auto`. When set to `auto`, blescan will try to find the port automatically by analyzing metadata of all serial ports.  
Default is `auto`.
- `baud_rate` (int): Specify the baud rate used for the xbee serial port.  
Default value is `9600`.
- `my_label` (string): This value is set as `node_identifier` value of the xbee module which allows other devices finding it in the network.   
Recommended (and default by blescan-backend) is to set this value equal to `devID`.
- `is_coordinator` (int): If set to `1`, the xbee module will be set up as coordinator of the network. Note, that this value can only be set to `1` for a single xbee module in the network!  
Default value is `0`.
- `internet_nodes` (list(string)): Specify a list of strings (`my_label` values of other xbee modules in the network) that are known to be connected to the internet. These nodes will be the target when sending data via xbee, as they will forward it to the internet. If sending a message throws an error, another module from this list is tried.  
Default value is empty.
- `pan` (int): Specify the PAN, i.e. the network ID for the xbee module. This value has to be the same for all xbee modules that should exist in the network. There has to be one coordinator in each network. Use values greater than `0`, because `0` is a special value for xbee modules. 

### BEACON

- `target_id` (string): Define the UUID to filter devices when looking for beacons. As we used iBeacons, every beacon transmitted this UUID.  
Default value is empty.
- `scans` (int): The amount of scans to keep in memory. See `threshold` below.    
Default value is `8`.
- `threshold` (int): Value above which a beacon is seen as "present". More specifically the beacon functionality looks every second if a beacon is inside the list of scanned bluetooth devices. For recognizing a beacon as "present", it has to be scanned at least `threshold/scans` times i.e. in the last `scans` seconds, if detected more than `threshold` times recognize it as "present". If the value falls below `threshol/scans`, the beacon is recognized to have left the area and the data is saved. This method stabilizes the detection a bit and reduces many short stays, when a beacon is right at the edge of being detected. The usecase is, that the beacons are used in places where people usually stay e.g. longer than 1 minute. If for any reason the beacon is not detected by bluetooth this stay would end, which is not the desired behaviour.  
Default value is `3`. 
- `storage` (list(string)): similar to `storage` of `COUNTING`. A list of keys of the section `STORAGE PATHS` that specifiy the location to save the data.  
Default value is empty which means not storing any beacon data.

### STORAGE PATHS

Here can custom keys be specified that are used in the `storage` list of each `COUNTING` and `BEACON`.
For example:  
`sd = /home/blescan/data`  
This means that in counting `storage = sd` is a valid value. The data will be stored (if possible) at `/home/blescan/data`.

## blescan-wrapper

The Wrapper program is executed in the autostart and checks for a connection to the backend.
The config file is in `etc/wrapper.conf`. 
When downloading an update from the server, the blescan configuration file will be saved in `etc/blescan.conf`.

The wrapper configuration consists of:
- `ignore_config_update` (int): If set to `1`, the wrapper will not check the timestamp for an update of the blescan config. Useful for debugging.  
Default is `0`.
- `devID` (int): The device ID. It is used for checking and downloading the corresponding config from the backend.  
There is no default value, as this is a required value.
- `url` (string): The url of the running backend consisting of IP and port.   
Default value is empty, which will result in not using the backend functionality.
- `ignore_config_update` (int): If set to `1`, the wrapper will not check the timestamp for an update of the blescan config. Useful for debugging.  
Default is `0`.