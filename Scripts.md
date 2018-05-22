### extract-audio
The main feature of this script, that it downmixes properly by default 5-channel video into 2-channel audio tracks (with 20% of front channels and 10% of back channels).

Example:
```basic
extract_audio "Howl's_Moving_Castle_(2004)_[1280x720,HDTV,x264,DTS].mkv" jpn -s 00:10 -e 120 -o out2.mp3
```

Extract japanese audiotrack from 10-th minute for 120 seconds and put it into out2.mp3.

[Download](https://raw.github.com/midenok/linux/master/scripts/extract-audio)

### split-audio
Install:
```
add-apt-repository -y ppa:flacon
apt-get update
aptitude install -r flacon
```
Install everything from [here](https://wiki.archlinux.org/index.php/CUE_Splitting)

```bash
split-audio()
{
    cue=${1%.*}.cue
    dst=${2:-mp3}
    mkdir -p "$dst"
    shnsplit -f "$cue" -t "%n %t" "$1" -d "$dst" -o 'cust ext=mp3 lame --quiet -m s --preset insane - %f'
}
```

### Uninstall from `apt/history.log`
[Source](https://unix.stackexchange.com/a/117469/87248)
```awk
date=2014-02-26
awk '$1=="Start-Date:" && $2=="'"$date"'" && got_date="yes" {}
  got_date=="yes" && $1=="Install:" && got_date="no" {
    for(i=2; i<=NF; i++) {
      if( $i !~ /,|\)/ && $(i+2) !~ /^automatic\)/ ) print $i } }' \
  /var/log/apt/history.log |
  xargs sudo apt-get -s remove
```
```awk
date=2014-02-26
awk '$1=="Start-Date:" && $2=="'"$date"'" && got_date="yes" {}
  got_date=="yes" && $1=="Install:" && got_date="no" {
    for(i=2; i<=NF; i++) {
      if( $i !~ /,|\)/ ) print $i } }' \
  /var/log/apt/history.log |
  xargs sudo apt-get -s remove
```