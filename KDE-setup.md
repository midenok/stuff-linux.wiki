System Settings -> Input Devices -> Keyboard Hardware and Layout -> Advanced -> Key sequence to kill the X server

Task Manager: Turn off Cycle task with mouse wheel

System Settings -> Configure -> Classic Tree View, Expand the first level automatically

System Settings -> Startup and Shutdown > Desktop Session > Disable the 'Confirm logout'

### Disable Tree View animation
1. compile and run:
```
QT_QPA_PLATFORMTHEME="qt5ct" qt5ct
```
2. Interface tab -> reenable 'Enable gui effects'; Apply
3. Uncheck it again; Apply