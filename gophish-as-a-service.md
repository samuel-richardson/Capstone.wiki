# Setup
/etc/systemd/system/gophish.service
```
[Unit]
Description=gophish-service

[Service]
Type=simple
WorkingDirectory=/opt/gophish/
ExecStart=/opt/gophish/gophish

[Install]
WantedBy=multi-user.target
```
Iptables entries for gophish. Iptables are used by default on Oracle Cloud and must be updated.
```
Chain INPUT (policy ACCEPT)
target     prot opt source               destination
ACCEPT     all  --  anywhere             anywhere             state RELATED,ESTABLISHED
ACCEPT     icmp --  anywhere             anywhere
ACCEPT     all  --  anywhere             anywhere
ACCEPT     udp  --  anywhere             anywhere             udp spt:ntp
ACCEPT     tcp  --  anywhere             anywhere             state NEW tcp dpt:ssh
ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:http
ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:https
REJECT     all  --  anywhere             anywhere             reject-with icmp-host-prohibited
```
# Accesing 
Access gophish admin pannel via ssh tunnel `ssh -N -L 0.0.0.0:8443:127.0.0.1:3333 ubuntu@129.80.111.106 -I phisher.pem`

# SMTP Sending Profile
The screenshot below shows the configuration of a sending profile; however, the SMTP service being used detected the use of go phish, so using the service through go phish or changing to a self-hosted SMTP server will need to be done. 
![image](https://github.com/user-attachments/assets/08d1522f-111b-49fa-9dd9-f73775d44921)
