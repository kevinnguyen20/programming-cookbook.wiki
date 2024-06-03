# IP

- Reserved IP addresses: https://www.auvik.com/franklyit/blog/special-ip-address-ranges/
- Dynamic DNS (DDNS): https://help.dyn.com/dynamic-dns/
- Static vs. dynamic routing: https://www.geeksforgeeks.org/difference-between-static-and-dynamic-routing/
- Practicing subnetting IPv4: https://subnetipv4.com/

## NAT

- One-to many NAT is also called port address translation (PAT), IP masquerading (Unix-like systems), NAT overload and many-to-one NAT. (Source: https://en.wikipedia.org/wiki/Network_address_translation)
- **Port forwarding**, sometimes called port mapping, allows computers or services in private networks to connect over the internet with other public or private computers or services. The router checks the NAT table for the specific IP address/port combination to see if there’s an open connection. If there is, the request is then passed along to the correct device on the internal network. Once that connection closes, the connection’s entry on the table is deleted. (Source: https://learn.g2.com/port-forwarding)
- Carrier-grade NAT (CGNAT): https://nfware.com/blog/what-is-the-difference-between-nat-and-cgnat. Solutions to provide services behind a CGNAT: https://superuser.com/questions/1258093/set-up-a-web-server-behind-a-carrier-grade-nat, and https://pagekite.net/

## IPv6

- Shortening IPv6 addresses: https://networklessons.com/ipv6/shortening-ipv6-addresses

The 64-bit interface identifier is automatically established randomly, obtained from a DHCPv6 server, or assigned manually. Extended Unique Identifier (EUI), as per RFC2373, allows a host to assign itself a unique 64-bit IP Version 6 interface identifier (this method is now not recommended for privacy reasons). This problem was resolved by issuing an update to the SLAAC protocol called “Privacy Extensions for Stateless Address Autoconfiguration in IPv6”, which is codified in [RFC 4941](https://datatracker.ietf.org/doc/html/rfc4941). Basically, your computer’s Ethernet interface no longer uses its MAC to fill in the last 48 of its IPv6 address. Instead it picks a series of bits randomly, and fills in the last 48 bits with the random bits. 

The Neighbor Discovery Protocol (NDP) uses Duplicate Address Detection (DAD, a technique used for Stateless Address Autoconfiguration (SLAAC)) to check whether an address in already in use.

**Note**: It is recommended to turn off IPv6 in the router's settings as long as no firewall exists.

### Sources

- https://en.wikipedia.org/wiki/IPv6_address
- https://community.cisco.com/t5/networking-knowledge-base/understanding-ipv6-eui-64-bit-address/ta-p/3116953
- https://www.internetsociety.org/resources/deploy360/2014/privacy-extensions-for-ipv6-slaac/