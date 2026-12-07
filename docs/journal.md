# Project Journal

## Day 0: Preparation
- Installed Git, VS Code, Docker, VirtualBox and Cisco Packet Tracer
- Created the GitHub repository ik-hub and the folder structure
- Created a Telegram bot for notifications
- Decision: the project must be 100% free and require no credit card.
  Everything runs locally with Docker. Cloud deployment will use a free tier without a card (e.g. Render).
- Decision: all documentation is written in English.
- Problems encountered: Telegram username was already taken, so I tried several names.

## Day 1: Network planning
- Wrote the IP addressing plan and the firewall rules (see network/addressing-plan.md)

## Day 1: Network build
- Built the topology in Packet Tracer (router-on-a-stick, 4 VLANs)
- Configured static IP addresses on all devices
- Verified inter-VLAN routing with ping: all VLANs can reach each other
- Known issue: guests can still reach servers and employees. ACLs will fix this.
- Problems encountered: the `ip config` command is invalid in Packet Tracer, the correct command is `ipconfig`.
  Pings sent before the PCs were configured stayed marked as "Failed" in the PDU list, so I retested from the command prompt.
- Next: DHCP and ACLs
## Day 1: DHCP
- Configured DHCP pools on R1 for Admin, Employees and Guests (addresses 1-20 excluded)
- Servers keep static IP addresses
- Verified that PCs receive addresses automatically
- Next: ACLs to block guests from internal networks
## Day 4: Access control lists
- Created ACLs EMPLOYEES-IN and GUESTS-IN on R1 (applied inbound on the sub-interfaces)
- Guests can no longer reach any internal network
- Employees can only reach the servers (web, DNS, ping), not the Admin VLAN
- Verified with ping and the web browser; blocked packets are counted in "show access-lists"
- Limitation: standard ACLs are stateless. A stateful firewall (pfSense) comes next.
