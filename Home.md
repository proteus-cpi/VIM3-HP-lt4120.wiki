# VIM3-HP-lt4120 Wiki

Welcome to the VIM3-HP-lt4120 wiki!

More details following that in [README.md](https://github.com/proteus-cpi/VIM3-HP-lt4120) 

## Configure Cellular Connections
[Configure Cellular Connections](https://docs.ubuntu.com/core/en/stacks/network/network-manager/docs/configure-cellular-connections)
```
$ nmcli c add type gsm ifname <interface> con-name <name> apn <operator_apn>
$ nmcli r wwan on
```
E.g. :
```
nmcli c add type gsm ifname cdc-wdm0 con-name TPG apn TPG
```
got:
```
Connection 'TPG' (cadf7944-7853-4dd8-b0c2-4798f44d66c2) successfully added.
```
And turn on the radio (```nmcli r ...```:

```
nmcli r wwan on
```
e.g. : 
```
root@Khadas:~# nmcli r wwan on
root@Khadas:~# echo $?
0
```
The parameter to ifname <interface> is that reported by ```sudo mmcli -m 0``` as ```System``` -> ```primary port: cdc-wdm0```. I.e.
```
           |   equipment id: 358894061657510
  --------------------------
  System   |         device: /sys/devices/platform/ff500000.dwc3/xhci-hcd.0.auto/usb1/1-1/1-1.3
           |        drivers: qmi_wwan
           |         plugin: Generic
           |   primary port: cdc-wdm0
           |          ports: cdc-wdm0 (qmi), wwan0 (net)
  --------------------------
  Status   |           lock: sim-pin2
           | unlock retries: sim-pin (3), sim-pin2 (3), sim-puk (10), sim-puk2 (10)
           |          state: connected

```


At this point the interface and routes should have been setup by Network Manager.

E.g. : 
```
root@Khadas:~# ping -I wwan0 8.8.8.8
PING 8.8.8.8 (8.8.8.8) from 10.11.12.200 wwan0: 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=55 time=174 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=55 time=15.1 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=55 time=17.4 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=55 time=16.3 ms
```
```
root@Khadas:~# ifconfig 
...
...
wwan0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.11.12.200  netmask 255.255.255.240  broadcast 10.11.12.207
        inet6 2405:800:8031:5d38:e871:914a:bcf8:6a21  prefixlen 64  scopeid 0x0<global>
        ether 0e:a6:22:9e:ca:ad  txqueuelen 1000  (Ethernet)
        RX packets 40  bytes 4628 (4.6 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 210  bytes 26685 (26.6 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

Now to disable the connection (turn off the wwan (only not all/wifi) radio):
```
root@Khadas:~# nmcli r wwan off
root@Khadas:~# echo $?
0
```
and

```
root@Khadas:~# ifconfig
...
...
wwan0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether 0e:a6:22:9e:ca:ad  txqueuelen 1000  (Ethernet)
        RX packets 42  bytes 5264 (5.2 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 308  bytes 39169 (39.1 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

## Re-enabling the connection
Check the connections existing:
```
nmcli c show

```
E.g.: 

```
root@Khadas:~# nmcli c show
NAME             UUID                                  TYPE      DEVICE   
Ifupdown (eth0)  681b428f-beaf-8932-dce4-687ed5bae28e  ethernet  eth0     
TPG              39c685d0-6415-480b-afdc-3744d17bd009  gsm       cdc-wdm0 

```
Make the connection up

```
nmcli c up TPG
```
Gets: 
```
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/10)
```
Turn off radio. The connection also goes down!

```
root@Khadas:~# nmcli r wwan off
root@Khadas:~# ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
...
...
wwan0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether 0e:a6:22:9e:ca:ad  txqueuelen 1000  (Ethernet)
        RX packets 60  bytes 7956 (7.9 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 549  bytes 69911 (69.9 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```

Turning off the radio sometimes causes the connection also goes down. (check with ```ifconfig wwan0```). In this case need to issue ```nmcli c up TPG``` after the ```nmcli r wwan on``` to get the connection back.

## Modify the connection properties

Modify properties of connections.

Turn on/off autoconnect

```
nmcli con mod f2041c59-1caa-4b8a-aac4-1560e52cec1b autoconnect yes
```

Add a DNS

```
nmcli con mod f2041c59-1caa-4b8a-aac4-1560e52cec1b +ipv4.dns 8.8.4.4
```

Disable IPv6

```
sudo nmcli c modify f2041c59-1caa-4b8a-aac4-1560e52cec1b ipv6.method ignore

```
Check with

```
sudo nmcli connection edit type gsm con-name f2041c59-1caa-4b8a-aac4-1560e52cec1b

nmcli> print ipv6.method
nmcli> quit
```

*** have to find a way to specify these are connection creation!


## Problems

1. After a warm reset (reboot without power cycling), the wwan refuses to come up
   * ```mmcli -L``` however shows the device as recognized and ```mmcli -m 0``` shows it to be active and registered!
   * ```sudo nmcli c up f2041c59-1caa-4b8a-aac4-1560e52cec1b``` normally fails.
   * ```sudo nmcli r wwan off``` followed by ```sudo nmcli r wwan on``` and a subsequent ```sudo nmcli c up XXXX ...``` some times recovers. But some times ```sudo nmcli r wwan off``` gets ignored (as indicated by the modem active led on the VIM3 extender board.
   * Repeating it some times recovers!

