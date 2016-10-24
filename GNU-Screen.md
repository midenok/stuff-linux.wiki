[Bug](https://github.com/midenok/linux/issues/11)

Tune with tack for F-keys to make easy shortcuts for screen ([How-to](https://github.com/midenok/linux/tree/master/screen))

[SuperUser question](http://superuser.com/posts/899192/edit)

NB: not all TCap codes are supported by Screen `bindkey -k`! F.ex. `kf44` (code `FY`, see `man 5 terminfo`) is not supported!

#### Configuring Konsole

1. Disable Global Shortcuts

    Special Application Settings -> Appearance & Fixes -> Ignore Global Shortcuts -> Force & Yes ([look](http://unix.stackexchange.com/questions/77980/suspending-the-global-kdex-windows-keyboard-shortcuts-while-specific-applicatio))

2. Select "XFree 4" keyboard in Profile (Default)

#### Screen terminfo does not contain info about function keys
```
Shift:
^[[1;2H    (kHOM)
^[[1;2F    (kEND)
^[[5;2~    (kPRV)
^[[6;2~    (kNXT)
^[[1;2D    (kLFT)
^[[1;2C    (kRIT)
^[[1;2A    (kri) (kUP)
^[[1;2B    (kind) (kDN)

Ctrl:
^[[1;5H    (kHOM5)
^[[1;5F    (kEND5)
^[[5;5~    (kPRV5)
^[[6;5~    (kNXT5)
^[[1;5D    (kLFT5)
^[[1;5C    (kRIT5)
^[[1;5A    (kUP5)
^[[1;5B    (kDN5)

Alt:
^[[1;3H    (kHOM3)
^[[1;3F    (kEND3)
^[[5;3~    (kPRV3)
^[[6;3~    (kNXT3)
^[[1;3A    (kUP3)
^[[1;3B    (kDN3)
^[[1;3D    (kLFT3)
^[[1;3C    (kRIT3)
```
These are unknown capabilities to `tic`:
```
kHOM5=\E[1;5H, kEND5=\E[1;5F, kPRV5=\E[5;5~, kNXT5=\E[6;5~, kLFT5=\E[1;5D, kRIT5=\E[1;5C, kUP5=\E[1;5A, kDN5=\E[1;5B,
kHOM3=\E[1;3H, kEND3=\E[1;3F, kPRV3=\E[5;3~, kNXT3=\E[6;3~, kLFT3=\E[1;3D, kRIT3=\E[1;3C, kUP3=\E[1;3A, kDN3=\E[1;3B,
```
How `tack` displays them for `xterm`?