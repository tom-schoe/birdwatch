Birdwatching / Bird feeder cam for esp32 cam modules. 

You have to add a "secrets.h" header file for this to work. 
The header contains the WiFi credentials. 

This was the initial release, a reworked version is coming soon. 

#pragma once

// WLAN-Zugangsdaten
static const char* WIFI_SSID = "YOUR_SSID";
static const char* WIFI_PASSWORD = "YOUR_PW";

// Lokaler Hostname für mDNS: http://birdwatch.local
static const char* DEVICE_HOSTNAME = "birdwatch";

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
