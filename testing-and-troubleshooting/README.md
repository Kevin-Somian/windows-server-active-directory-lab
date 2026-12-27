# Testing and Troubleshooting

I verified the domain join, policy and access controls in my Active Directory lab. Windows DHCP served leases after correcting the assigned address range.

In a separate DNS exercise the lookup script initially returned NXDOMAIN for the two client aliases. I checked the SOA serial numbers after the zone transfers and queried Windows directly. The secondary DNS answered using Rocky records. The separate DNS DHCP lease test was incomplete.

[Original evidence](../screenshots/README.md)
