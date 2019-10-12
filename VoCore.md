# VoCore

## allow wifi clients to talk to each other

By default the openwrt install will isolate the wifi. the setting to un-isolate it does not work on its own, since it depends on another setting (enabling multicast to unicast), but setting that will implicitly un-isolate the network.

Change `/etc/config/network`, add the last `option` line:

```
config interface 'lan'
	option macaddr '' # redacted
	option type 'bridge'
	option proto 'static'
	option ipaddr '192.168.61.1'
	option netmask '255.255.255.0'
	option ip6assign '60'
	option ifname 'eth0.1'
	option multicast_to_unicast '0'  # add this setting
```

Without this things like Chromecast will not work. 