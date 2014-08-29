#### Filter out uninteresting traffic
```
tcpdump -ni eth1 not icmp and not ipx and not stp and not arp and not ip6 and not tcp port 443 \
and not tcp port 80 and not tcp port 5223 and not tcp port 5222 and not tcp port 5228 and \
not tcp port 5190 and not tcp port 993 and not tcp port 22 and not port 53 and \
not dst 255.255.255.255 and not dst 192.168.1.255 and not dst net 224.0.0.0/4 and \
not multicast and not broadcast and not ether proto 0x872d
```