# IPv6 DIsable

in /etc/sysctl add the following.

```
################################################
# Disable IPv6
################################################
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```