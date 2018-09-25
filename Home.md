### Display all zones
`firewall-cmd --get-zones`

### Display active zones
firewall-cmd --get-active-zones

### List attributes for zone
firewall-cmd --zone=public --list-all

### Add inbound service to an interface
firewall-cmd --permanent --zone=public --add-service=ssh

### Permit all IP services on an interface
firewall-cmd --permanent --zone=internal --add-protocol=ip

### Remove inbound service from an interface
firewall-cmd --permanent --zone=public --remove-service=ssh

### Add inbound service to an interface with a rich rule
firewall-cmd --permanent --zone=internal --add-rich-rule='rule family=ipv4 source address="5.0.0.0/8" service name="ssh" accept'

### Block IP address on an interface
firewall-cmd --permanent --zone=drop --add-source=5.5.5.5

### Change default behavior of --set-target=DEFAULT to --set-target=DROP to reset connections instead of timeout
firewall-cmd --permanent --zone=public --set-target=DROP

### NAT/PAT to interfaces in zone public
firewall-cmd --permanent --zone=public --add-masquerade

### Add a zone
firewall-cmd --permanent --new-zone=web

### Change zone of interface
firewall-cmd --permanent --zone=internal --change-interface=eth0

