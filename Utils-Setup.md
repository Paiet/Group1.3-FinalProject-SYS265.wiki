# SET UP UTILS:

## NETWORK:

* IP: `10.0.5.30/24`

* Firewall/Gateway: `10.0.5.2`

* Primary DNS: `10.0.5.5`

* Secondary DNS: `10.0.5.6`

* Search Domain: `group3.local`

## Set Hostname:

* Utils-group3

## Join to Domain:

* `yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`
* `realm join --user=adm@group3.local group3.local`