# Network Addressing Plan

Fictional company: Mustermann GmbH (15 employees, one office).

## VLANs

| VLAN ID | Name      | Network          | Gateway       | Purpose                          |
|---------|-----------|------------------|---------------|----------------------------------|
| 10      | Admin     | 192.168.10.0/24  | 192.168.10.1  | IT technician workstation        |
| 20      | Employees | 192.168.20.0/24  | 192.168.20.1  | Employee PCs, printer            |
| 30      | Servers   | 192.168.30.0/24  | 192.168.30.1  | Web server, ticketing server     |
| 99      | Guests    | 192.168.99.0/24  | 192.168.99.1  | Visitor Wi-Fi                    |

## Static IP addresses (test devices)

| Device      | IP address     | Subnet mask   | Gateway       |
|-------------|----------------|---------------|---------------|
| PC-Admin    | 192.168.10.10  | 255.255.255.0 | 192.168.10.1  |
| PC-Employee | 192.168.20.10  | 255.255.255.0 | 192.168.20.1  |
| Server-Web  | 192.168.30.10  | 255.255.255.0 | 192.168.30.1  |
| PC-Guest    | 192.168.99.10  | 255.255.255.0 | 192.168.99.1  |

## Switch ports

| Port    | Mode   | VLAN | Device      |
|---------|--------|------|-------------|
| Fa0/1   | Access | 10   | PC-Admin    |
| Fa0/2   | Access | 20   | PC-Employee |
| Fa0/3   | Access | 30   | Server-Web  |
| Fa0/4   | Access | 99   | PC-Guest    |
| Gi0/1   | Trunk  | all  | Router R1   |

## Firewall rules

| Source    | Destination                      | Action |
|-----------|----------------------------------|--------|
| Admin     | Any                              | Allow  |
| Employees | Servers (web and tickets only)   | Allow  |
| Employees | Admin                            | Deny   |
| Guests    | Internet only                    | Allow  |
| Guests    | Employees, Servers, Admin        | Deny   |
| Servers   | Internet (updates)               | Allow  |