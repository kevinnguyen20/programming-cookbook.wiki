# Networks

## Reasons for Network Problems

- Cable
- NIC Driver
- IP Configuration
- Program Settings

## Useful Tools

- https://ping.eu/

## Check List

1. ping
2. Link
3. Cable
4. IP
5. Firewall
6. DNS
7. Application

## Windows

### NIC Configurations

```
ipconfig /all
```

### Display ARP Cache

```
arp -a
```

### Renew DHCP Lease

Reset IP configuration:
```
ipconfig /release
```
*Note*: Don't apply this command on a remote station. It won't be reachable as it has no IP configuration!

Log on to the DHCP server again:
```
ipconfig /renew
```