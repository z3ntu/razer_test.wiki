## D-Bus
Files (from mingw-w64-dbus on Arch Linux):
```
dbus-daemon.exe
libdbus-1-3.dll
libexpat-1.dll
session.conf
```
Start:
```
dbus-daemon.exe --config-file=.\session.conf
```
## razer_test
Files (from AppVeyor CI + the libdbus.dll from mingw-w64-dbus on Arch Linux):
```
hidapi.dll
libdbus-1-3.dll
Qt5Core.dll
Qt5DBus.dll
razer_test.exe
```
Start:
```
razer_test.exe --devel
```
## RazerGenie
See https://github.com/z3ntu/RazerGenie/wiki/Windows