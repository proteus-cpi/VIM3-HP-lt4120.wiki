Welcome to the VIM3-HP-lt4120 wiki!

More details following that in README.md

# Configure Cellular Connections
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
```
nmcli r wwan on
```
e.g. : 
```
root@Khadas:~# nmcli r wwan on
root@Khadas:~# echo $?
0
```
The parameter to ifname <interface> is that reported by ```sudo mmcli -m 0``` as ```System``` -> ```primary port: cdc-wdm0```