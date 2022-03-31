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

Log on to the DHCP server again:
```
ipconfig /renew
```