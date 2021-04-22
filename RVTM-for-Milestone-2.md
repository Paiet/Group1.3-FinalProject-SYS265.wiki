| Requirement | POC Test | Expected Results | Actual Results | Pass/fail |
|---|---|---|---|---|
| Nicholas Martel  | Turn off DHCP2 and ipconfig/release and /renew from W1  | I should be able to ping dhcp2 and have no return. I should then ipconfig /release and ipconfig /renew. I should then have an IP address | Expected | Pass |
| Nicholas Martel  | Show that each machine is networked  | Do a Ping /all to show that all computers are networked without any not showing up | Expected  | Pass |
| Nicholas Martel  | Use ansible to ping all your systems  | I should be able to get a response from all systems except the Windows systems, which will give errors. | Expected  | Failed  |
| Nicholas Martel | Visit util box to demonstrate nginx setup | I should be able to curl the util box and get a default NGINX config page. | Expected | Failed |