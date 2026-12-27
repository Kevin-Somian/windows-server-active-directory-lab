# Windows Server and Active Directory Lab

Kevin Somian | SAT3611 Infrastructure Service Administration and Security

## Purpose

The purpose of this lab was to understand how a company can manage computers and users from one location instead of having to configure each computer individually. I used Windows Server and a Windows client in a virtual lab to work with Active Directory, DNS, DHCP and Group Policy.

## Active Directory

I set up Active Directory Domain Services on Windows Server 2022 and configured the domain ad.kevinlab.test. I joined a Windows client to the domain so that it could use the domain's accounts and settings.

I created an organizational unit called KevinLab-Users and a security group called KevinLab-IT. This helped me understand the difference between organizing accounts and giving users permissions.

## Group Policy and file access

I used Group Policy to restrict access to Control Panel. I also worked with shared folders and access control lists to test how permissions affect what a user can access. The goal was to manage access based on what a user needed instead of giving everyone the same permissions.

## DHCP

I worked with DHCP on both Rocky Linux and Windows Server. One problem I ran into was using the correct address range and making sure the right server was assigning leases. After correcting the range I verified that Windows DHCP was serving leases in the lab.

## DNS

I also completed a separate DNS exercise using Windows Server 2012 R2, Rocky Linux, Fedora and Windows 10. I configured forward and reverse lookup records, tested name resolution from Fedora and transferred zones from Rocky BIND to Windows DNS.

I used the following command to run my lookup script and save its output.

./nslookup-lab5.sh 2&gt;&amp;1 | tee nslookup-lab5-output.txt

The initial test returned NXDOMAIN for two client aliases. After the zone transfers I checked the SOA serial numbers and queried the Windows secondary DNS server directly with nslookup. The server returned the record from Rocky's zone. The DHCP lease test in this separate DNS exercise was incomplete due to limited available addresses and the existing Active Directory lab.

### DNS forward lookup zone

[Forward lookup zone showing client records](../screenshots/dns-forward-zone.png)

### DNS reverse lookup zone

[Reverse lookup zone showing PTR records](../screenshots/dns-reverse-zone.png)

These are screenshots from my DNS exercise, not screenshots of the separate Windows Server 2022 domain setup.

## What I learned

I learned how DNS, DHCP and Active Directory depend on each other. When a client cannot join a domain or communicate with other systems, I need to check the network configuration and DNS before assuming something is wrong with Active Directory. I also learned why testing access from the user's perspective is important when configuring permissions and policies.

All of this work was completed in a virtual lab environment.
