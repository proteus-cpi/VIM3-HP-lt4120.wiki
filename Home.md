Welcome to the VIM3-HP-lt4120 wiki!

More details following that in README.md

# Configure Cellular Connections
[Configure Cellular Connections](https://docs.ubuntu.com/core/en/stacks/network/network-manager/docs/configure-cellular-connections)
```
nmcli c add type gsm ifname wwan0 con-name TPG apn TPG
nmcli r wwan on
```