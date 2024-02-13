## Configuration
blescan offers an easy possibility to configure the program.
As program argument you can pass a config-file, which will be read at startup:  
`$ python blescan/main.py [path_to_config]`.  
Values that are not present inside this file will be filled with default values in `blescan/config.py`.

Note: To make this process even easier with multiple devices, one of the main purposes of the blescan-backend is to generate configs that will be automatically downloaded when a raspberry boots with an internet connection.
For more information on this, look up the wiki of blescan-backend.  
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
- `port` (str): specify the port to use for the xbee module. This can either be the specific port (e.g. `/dev/ttyUSB0`) or `auto`. When set to `auto`, blescan will try to find the port automatically by analyzing metadata of all serial ports.  
Default is `auto`.