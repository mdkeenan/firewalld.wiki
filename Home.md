### Display all zones
firewall-cmd --get-zones

### Display active zones
firewall-cmd --get-active-zones

### List attributes for zone
firewall-cmd --zone=public --list-all

### Add inbound service to an interface
firewall-cmd --permanent --zone=public --add-service=ssh

### Remove inbound service from an interface
firewall-cmd --permanent --zone=public --remove-service=ssh

### Add inbound service to an interface with a rich rule
firewall-cmd --permanent --zone=internal --add-rich-rule='rule family=ipv4 source address="1.1.1.0/8" service name="samba" accept'

### Block IP address on an interface
firewall-cmd --permanent --zone=drop --add-source=5.5.5.5

### NAT/PAT to interfaces in zone public
firewall-cmd --permanent --zone=public --add-masquerade

