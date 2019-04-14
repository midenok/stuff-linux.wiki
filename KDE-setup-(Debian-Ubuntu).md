### System Settings
* Input Devices -> Keyboard Hardware and Layout -> Advanced -> Key sequence to kill the X server
* Configure -> Classic Tree View, Expand the first level automatically
* Startup and Shutdown > Desktop Session > Disable the 'Confirm logout'

#### Task switcher
Install `kwin-addons`

* Workspace > Window Management > Task Switcher: select task switcher **Large icons**

### Task Manager
Turn off **Cycle task with mouse wheel**

### Kate
#### Disable dangling .swp files
* Settings > Configure Kate > Open/Save > Advanced > Swap file: **Disable**

### Networks
Install the `plasma-nm` package. After that, add it to the KDE taskbar via the Panel options > Add widgets > Networks menu

### Disable Tree View animation
1. compile and run:
```
QT_QPA_PLATFORMTHEME="qt5ct" qt5ct
```
2. Interface tab -> reenable 'Enable gui effects'; Apply
3. Uncheck it again; Apply

### Install
#### indicator-cpufreq
Systray governor switcher icon.