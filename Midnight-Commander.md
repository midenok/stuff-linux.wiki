#### [Internal editor hotkeys](http://www.softpanorama.org/OFM/MC/mcedit.shtml#Hotkeys)

### MC problem
A long lasting disease of Midnight Commander in desynchronization of panels with command subshell.

##### To reproduce:
1. type Ctrl+O
2. enter some string
```basic
etc$ asdf
```
3. type Ctrl+O again
4. change directory in current panel  
  _You will see, that subshell prompt retains its prompt on `etc$ `_
5. try to run some binary from panel or by typing command below panels  
  _You will see error message:_ **The shell is already running a command**

##### Expected behaviour:
* CWD of subshell prompt changes synchronously
* But, nevertheless the prompt retains its typed text
* Commands are run without any problems

Note: my newer system behaves differently, gluing panel command with subshell command (which is not very good, but better than above).

To be continued...