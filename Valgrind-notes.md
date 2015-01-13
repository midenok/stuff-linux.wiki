#### Leak check
```
valgrind \
    --log-file=valgrind.log \
    --num-callers=30 \
    --leak-check=full \
    --track-origins=no \
    "$@"
```

#### Memory corruption check
```
valgrind \
    --leak-check=no \
    --track-origins=yes \
    "$@"
```
