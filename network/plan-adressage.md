# Network Addressing Plan

Fictional company: Mustermann GmbH (15 employees, one office).

## VLANs

| VLAN ID | Name      | Network          | Gateway       | Purpose                          |
|---------|-----------|------------------|---------------|----------------------------------|
| 10      | Admin     | 192.168.10.0/24  | 192.168.10.1  | IT technician workstation        |
| 20      | Employees | 192.168.20.0/24  | 192.168.20.1  | Employee PCs, printer            |
| 30      | Servers   | 192.168.30.0/24  | 192.168.30.1  | Web server, ticketing server     |
| 99      | Guests    | 192.168.99.0/24  | 192.168.99.1  | Visitor Wi-Fi                    |

## Firewall rules

| Source    | Destination                      | Action |
|-----------|----------------------------------|--------|
| Admin     | Any                              | Allow  |
| Employees | Servers (web and tickets only)   | Allow  |
| Employees | Admin                            | Deny   |
| Guests    | Internet only                    | Allow  |
| Guests    | Employees, Servers, Admin        | Deny   |
| Servers   | Internet (updates)               | Allow  |