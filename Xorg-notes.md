/etc/Xsession (and /etc/Xsession.d) is per-user scripts. I.e. it is run only after login!

* Use `xbindkeys` to hook key combinations and `xdotool` to translate them to various Xorg actions.

Keyboard repeaters:

* xdotool (cmd ui)
* xvkbd (cmd & graphical ui)
* xmacro (also listens for recording sequences)

Keyboard listeners:

* xbindkeys
* sxhkd

Low level listeners:

* evrouter

xdotool [problem](http://askubuntu.com/questions/455762/xbindkeys-wont-work-properly): will not replay keys if they are already pressed.

Getting info about resources and settings:

* xwininfo
* xev
* xdpyinfo
* xprop

Changing Xorg settings at runtime:

*
