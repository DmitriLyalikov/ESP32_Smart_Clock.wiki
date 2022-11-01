Instead of reflashing with menuconfig utility, it would be convenient for the system to enter into a default state, and the user can access and set/read/change all user settings. Some settings that will benefit from this are:
* Weather Server API key
* Weather location (City, state, country, geolocation)
* Time zone
* Wifi SSID, Authentication, Password
* Some simple functions like turning off, restarting, or refreshing weather/time immediately.

Upon committing these changes, esp_restart would be called and would reinitialize with these new settings. This must guarantee microcontroller can reset all hardware back to initial state and reconfigure. 

Menuconfig controls the setting of Macros only, which are set during compilation (preprocessing). This means that user defined or default macros are only changed via menuconfig. At runtime, a function can be called to overrride over BLE to change these settings however. This will be the design

