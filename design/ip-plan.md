# Qalam Bureautique (fictional): flat network IP plan

Network: 10.20.0.0/24 (libvirt NAT network qalam-lan)
Gateway: 10.20.0.1
DHCP: 10.20.0.100 to 10.20.0.200

| Host         | Role                          | Address |
|--------------|-------------------------------|---------|
| fileserver01 | Windows file server           | DHCP    |
| pc01         | Windows client (if RAM fits)  | DHCP    |
| visitor01    | Visitor laptop                | DHCP    |

Flat on purpose: a visitor can reach the file server (finding F-01).
