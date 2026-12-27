# Configuration

## Domain and access

Windows Server 2022 domain: ad.kevinlab.test. Organizational unit: KevinLab-Users. Security group: KevinLab-IT. The client joined the domain and I configured a Group Policy to restrict Control Panel. I used SMB and NTFS permissions to test access.

## DNS exercise

I used Rocky BIND as the primary DNS server and Windows Server DNS as the secondary. I created A, CNAME and PTR records. I used nslookup to test the DNS server directly. The complete lookup script was not available for this repository.

./nslookup-lab5.sh 2&gt;&amp;1 | tee nslookup-lab5-output.txt
