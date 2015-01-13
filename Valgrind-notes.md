#### Leak check
```
valgrind \
    --log-file=valgrind.log \
    --num-callers=30 \
    --leak-check=full \
    --track-origins=no \
    "$@"
```
_Reachable blocks (those to which a pointer was found) are not shown.                            
To see them, rerun with: `--leak-check=full --show-reachable=yes`_

#### Memory corruption check
```
valgrind \
    --leak-check=no \
    --track-origins=yes \
    "$@"
```
_Use `--track-origins=yes` to see where uninitialised values come from_


#### Suppressions example
```
{                                                                                                        
   <1>                                                                                                   
   Memcheck:Leak                                                                                         
   ...                                                                                                   
   fun:OCIEnvCreate                                                                                      
}
```
_Use `--demangle=no` to get mangled names (suppressions doesn't work with demangled names)._