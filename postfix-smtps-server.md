# Postfix configs
The certs in the main.cf config below were made by letsencypts certbot utility. `sudo certbot certonly --standalone -d mail.limerock.xyz`. This also relies on the configuration of the DNS record.
/etc/postfix/main.cf
```
# Basic Settings
myhostname = mail.limerock.xyz
mydomain = limerock.xyz
myorigin = $mydomain

# Networking Settings
inet_interfaces = all
inet_protocols = ipv4
mydestination = $myhostname, localhost.$mydomain, localhost

# Restrict Access
mynetworks = 10.0.0.0/24 127.0.0.0/8

# Secure Mail Delivery
smtpd_tls_cert_file = /etc/letsencrypt/live/mail.limerock.xyz/fullchain.pem
smtpd_tls_key_file = /etc/letsencrypt/live/mail.limerock.xyz/privkey.pem
smtpd_use_tls = yes
smtpd_tls_auth_only = yes
smtpd_tls_security_level = encrypt

# SMTPS Configuration
smtpd_recipient_restrictions = permit_mynetworks, reject_unauth_destination
smtpd_tls_protocols = !SSLv2, !SSLv3

# Port Configuration
smtpd_sasl_auth_enable = no
smtpd_tls_wrappermode = yes
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
```
/etc/postfix/master.cf had the below config added.
```
smtps     inet  n       -       y       -       -       smtpd
  -o syslog_name=postfix/smtps
  -o smtpd_tls_wrappermode=yes
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
  -o smtpd_recipient_restrictions=permit_mynetworks,permit_sasl_authenticated,reject
  -o smtpd_sasl_type=dovecot
  -o smtpd_sasl_path=private/auth
```
