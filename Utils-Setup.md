SET UP UTILS:

NETWORK:
- ip: 10.0.5.30/24
- gateway: 10.0.5.2
- DNS 1: 10.0.5.5
- DNS 2: 10.0.5.6
- Search Domain: group3.local

Set Hostname:
- Utils-group3

Join to Domain:
- yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
- realm join --user=adm@group3.local group3.local