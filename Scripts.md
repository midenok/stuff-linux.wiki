### extract-audio
The main feature of this script, that it downmixes properly by default 5-channel video into 2-channel audio tracks (with 20% of front channels and 10% of back channels).

Example:
```basic
extract_audio "Howl's_Moving_Castle_(2004)_[1280x720,HDTV,x264,DTS].mkv" jpn -s 00:10 -e 120 -o out2.mp3
```

Extract japanese audiotrack from 10-th minute for 120 seconds and put it into out2.mp3.

[Download](https://raw.github.com/midenok/linux/master/scripts/extract-audio)