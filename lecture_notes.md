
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

The Link Layer doesn't scale up to the internet. Broadcasts (ARP) would jam up the internet if every device is requesting to everyone if someone has a specific IP address, and forwarding tables would need billions of entries which doesn't scale. That is why we have hierarchical addresses with Autonomous Systems higher up.

## Nothing is guaranteed by the IP protocol
The IP protocol only offers "best-effort" for guaranteed delivery, in order packet delivery, etc.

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

The lowest address in a subnet is the network address, and the highest is the broadcast.

Example: 10.137.0.16/28. 28 means we 4 host bits (32 - prefix) and 2^4 = 16 addresses. 
- Network: 10.137.0.16
- Network: 10.137.0.31
- Usable hosts: .17 to .30 (14 addresses).

## IPv4 Reserved Addresses

- Localhost: 127.0.0.1 (actually the entire 127/8 range).
- Local private networks: 10/8, 172.16/12, 192.168/16, ...
- Multicast: 224. - 239. (Most-significant bit pattern of 1110).
- Limit (local) broadcast: 255.255.255.255/32.
- Complete list: link

These are not routable on the internet and are reserved for special local purposes.

## NAT: One Public Address, Many Hosts

Router does Network Address Translation (NAT) for distinguishing devices by mapping ports to devices. The router replaces out coming packages with its own external IP address and assigns a free port which get written in the NAT table to identify devices.

## NAT: Usability vs. Security Impact
- What it buys: many hosts behind one address (IPv4 conservation), and no unsolicited inbound connection - there is no table entry to deliver it to.
- What it costs: end-to-end connectivity (P2P, VoIP, self-hosted services), attribution (the world sees the gateway, not the device), and state (a reboot clears the table)
- What opens holes: UPnP and NAT-PMP let an application ask the router for a forward, and under CGNAT you share the address with strangers and cannot forward at all.
- It is not a firewall: it forwards whatever is solicited, and a phishing click is solicited.

## Routing: One Hop at a time

- A router forwards by looking the destination up in a forwarding table and sending the packet to the next hop. It never hole path - the next router repeats the lookup.

Which destination is chosen for each hop? The longest prefix matches are picked as they get closer to the correct destination.

Example: 10.0.0.0/8 and 10.1.1.0/24 both are in the table, 10.1.1.7 follows the /24 because it is the more specific claim (matches 10.1.1.X)

## Internet Routing
- Autonomous Systems (Networks under one administration) connect each to some other AS and use the Border Gateway Protocol (BGP) to exchange information and create routing tables.

A sub-prefix hijack means you announce you have a more specific route than the correct route so you redirect packets to your AS.

## Transport Layer
Provides end-to-end connectivity between processes / programs, identified by port numbers.

### TCP
- Connection-oriented: a three-way handshake (SYN, SYN-ACK, ACK) before any data moves.
- Delivery guaranteed: flow and congestion control.
- Carries HTTP, SMTP, SSH.

TCP protocol is used for reliable data transmissions where every byte must arrive. (Data transfers, etc.).

### UDP
- Connection-less: no handshake, no state kept, no guarantees.
- Nothing to set up, which is why it is fast.
- Carries DNS, streaming, voice over IP (VoIP)

UDP protocol is used for fast data transmissions, where latency matters more than reliability (Video/Audio streaming, video games, etc.).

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

## TLS Handshake: Setting Up the Key
1. The client sends ClientHello: the versions and suites it supports, a random value, the server name (SNI), and its key share.
2.  The server sends ServerHello: the suite it chose its random value, its certificate and chain, and its key share.
3. The secure connection is established: both sides hold the same key after one round trip, because the client’s share was in its first message (older versions needed two).

## Remote Administration: Telnet vs SSH
Telnet is in clear-text, passwords included and SSH is the encrypted replacement.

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

A new device broadcasts a request for a DHCP server. Any device on the LAN can reply, and the client usually accepts the first offer, so an attacker can act as a rogue DHCP server.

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
Tor hides who is talking to whom from any single observer by routing through 3 relays with layered encryption, but an adversary who sees both ends can still correlate traffic, and the exit relay sees unencrypted content.
