
### Lecture 1 - Introduction to Cyber Security

### Attack Surface 
### History of Cyber Attacks
### Malware Mechanisms
### Cyber Defence
### CIA Triad
### Design Principles


---

# Lecture 7 Computer Networks (Part 2)

## Node-to-Node delivery on the same network

- Protocols: Ethernet, Wi-Fi, Bluetooth, USB, NFC, RFID, ...
- Address: MAC (hardware) address

It doesn't work on the internet because the broadcast would jam up the internet.

## Network Layer Functions
Delivery of packets to devices anywhere in the network.
This requires:

- Addressing: each device is assigned a unique IP address.
- Packetization: Divide data into manageable packets.
- Routing: Direct packets across the network from source to destination.

## IPv4 Address

- 32 bits, written as four decimal octets (0-255) separated by dots: 10.137.0.18.
- High end bits are network identifier, low end bits are the host address, the boundary is variable.

## CIDR (Classless Inter-Domain Routing)

- 10.137.0.18/28: 28 network + 4 host bits.
- 4 host bits => 2^4 = 16 address = 14 host bits + network + broadcast. (/31 uses both its addresses, /32 is just one host)
- .18 is not in 10.137.0.0/28: it sits in 10.137.0.16/28

lowest num in subnet is the network, highest is broadcast?

## IPv4 Reserved Addresses

- Localhost: 127.0.0.1 (actually the entire 127/8 range.
- Local private networks: 10/8, 172.16/12, 192.168/16, ...
- Multicast: 224. - 239. (Most-significant bit pattern of 1110).
- Limit (local) broadcast: 255.255.255.255/32.
- Complete list: link

These are not routable on the internet.

## NAT: One Public Address, Many Hosts

Router does Network Address Translation (NAT) for distinguishing devices by mapping ports to devices. The router replaces out coming packages with its own external IP address and assigns a free port which get written in the NAT table to identify devices.

## NAT: Usability vs. Security Impact
- What it buys: many hosts behind one address (IPv4 conservation), and no unsolicited inbound connection - there is no table entry to deliver it to.
- What it costs: end-to-end connectivity (P2P, VoIP, self-hosted services), attribution (the world sees the gateway, not the device), and state (a reboot clears the table)
- What opens holes: UPnP and NAT-PMP let an application ask the router for a forward, and under CGNAT you share the address with strangers and cannot forward at all.
- It is not a firewall: it forwards whatever is solicited, and a phishing click is solicited.

## Transport Layer
Provides end-to-end connectivity between processes / programs, identified by port numbers.

### TCP
- Connection-oriented: a three-way handshake (SYN, SYN-ACK, ACK) before any data moves.
- Delivery guaranteed: flow and congestion control.
- Carries HTTP, SMTP, SSH.

### UDP
- Connection-less: no handshake, no state kept, no guarantees.
- Nothing to set up, which is why it is fast.
- Carries DNS, streaming, voice over IP (VoIP)

## Where the Transport Layer is attacked

- SYN flooding, TCP
	- half-open connections, never completed
	- the state table fills; real clients are refused
	- defense: SYN cookies
- Source spoofing, UDP
	- no handshake, so no verification of the sender
	- small query, large answer, aimed elsewhere
	- defense: ingress filtering (BCP 38), no open resolvers
- The Pattern: each attack abuses something the protocol needs to do its job.

## TLS (Transport Layer Security)

- Between the application and TCP: it wraps HTTP, SMTP, IMAP.
- It buys confidentiality, integrity and authentication.
- It hides the payload, not the connection: addresses, ports, byte counts and timing stay visible.
- Authenticity != honesty: a valid certificate is not a safe site.

### Security Context: the firewall's blind spot
- A firewall cannot see inside an HTTPS stream, but it can see where it goes.

## Remote Administration: Telnet vs SSH

## Hardening SSH
SSH runs on almost every server: guessing passwords and usernames is the cheapest attack there is.
- Keys, no passwords: PasswordAuthentication no - a key cannot be guessed.
- No root login: PermitRootLogin no - log in as yourself, then escalate deliberately.
- Only the accounts that need it: AllowUsers, and disable the rest.
- Slow the guessing down: fail2ban, rate limits, and a firewall rule for the addresses that administer the box.
- Expose less: bind to a management network or require a jump host, rather than listening on the public Internet.

## DNS (Port 53)

- Names to addresses
	- ru.is -> 76.76.21.21 today: the name is for people, the address is what routers use.
	- A resolver answer from its cache or walks from the root; ask it with dig ru.is.
- Why it is worth attacking
	- UDP and clear text by default, no authentication: whoever answers first is believed.
	- Cache poisoning, tunneling, amplification, typo-squatting.

## DHCP (Ports 67/68)

- Assigns addresses
	- Hands a new device its IP address, gateway, DNS servers and net-mask - everything it needs to join the network.
- No authentication
	- Rougue DHCP: an attacker races the real server and answers first, handing the victim its own gateway - a Man-in-the-Middle from the first packet.

A new device broadcasts to find the router. A malicious router can be used??

## Virtual Private Networks (VPN)
- What it is: an encrypted tunnel to a gateway.
- Past that gateway, you are the gateway.
- Buys: privacy on the path — hotel Wi-Fi, the ISP.
- Buys: a different source address.
- Does not buy anonymity: the operator sees every destination.
- Does not fix a compromised laptop.
- “No logs” is a vendor claim.
- Trust moves; it does not disappear.

## Tor
Good anonymity?

## Tools:
