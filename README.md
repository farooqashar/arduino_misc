# Misc Arduino

This repository contains miscellaneous Arduino files to be used with an ESP32 microcontroller.


## Wi-Fi setup

The `weather` and `ManualHunt` sketches read the Wi-Fi network name and password from a `secrets.h` file in their own folder. Copy `secrets.example.h` to `secrets.h` in that folder and fill in your network details before compiling. `secrets.h` is gitignored, so it stays out of the repo.
