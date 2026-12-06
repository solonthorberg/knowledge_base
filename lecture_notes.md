
### Lecture 1 - Introduction to Cyber Security

### Attack Surface 
### History of Cyber Attacks
### Malware Mechanisms
### Cyber Defence
### CIA Triad
### Design Principles


---

# Lecture 6 OSINT & OPSEC

## Open Source Intelligence (OSINT)

The practice of collecting, analyzing and deciding on information that s publicly available and legally accessible.

OSINT vs.  Classified Intelligence
- Does not involve hacking, spying, or stealing restricted data.
- Relies entirely on data found in the public domain.

OSINT encompasses:
- The Internet (search engines, social media, discussion boards, domain registrations).
- Government & public records (court filings, property records, consensus data, financial records, annual reports).
- Grey literature (technical reports, whitepapers, conference proceedings, metadata, GitHub commit history).
- Mass media (news broadcasts, print media, radio).

### Applications in Cybersecurity

Red Team: Penetration Testing
- Gathering info before touching a server.
- Mapping network infrastructure via public DNS records.
- Identifying employees for social engineering tests.

Blue Team: Defense
- Monitoring "paste sites" (e.g., Pastebin) for leaked credentials.
- Tracking threat actors on dark web forums.
- Scanning for accidental public code repository leaks.

### Applications in Other Sectors

- Law Enforcement & Intelligence (counter terrorism and tracking criminal networks without needing warrants for private data).
- Business Intelligence (competitive analysis and supply chain verification).
- Journalism (fact-checking and geolocation of events, verifying war zone footage using satelliite imagery and landmarks).

### Malicious Applications (Black Hats)

- Target Profiling (using LinkedIn to identify SysAdmins and their tech stack).
- Social Engineering (spear-phising emails based on social media posts).
- Doxing / doc dropping (aggregating disparate data points to reveal a user's identity and address in order to intimidate, harass or endanger).

### Tools and Techniques

- Using commands to filter results for specific data types.
- Alternative search engines (different rankings and different vendor promises).
- OSINT Framework for different tools.
- DNS Records (describe a company's suppliers, not only its addresses).
- Certificates/crt.sh (finds subdomains, internal and staging hostnames).
- Metadata in Documents (e.g., author, software & version, creation & modification dates in PDFs).
- Technology Stack Fingerprinting (response headers, HTML, Wappanalyzer, job ads).

## Operational Security (OPSEC)

The process of protecting individual pieces of data that could be grouped together to give away critical information (like your identity or location).

The risk:
- Every website logs your IP address, device type, and "Referrer".
- Reciprocal Surveillance: if you investigate a sophisticated target, they read their server logs and seee who is looking and from where.

### Protecting Hardware & Software

Isolating the research environment to protect the host machine from malware and trackers.
- Virtual Machines (VMs).
- Tails OS: an amnesic live system on a USB stick, all traffic through Tor.

### Hiding Location & Identity

- Location (VPN, Tor, a network that is not yours - keeps your address from target but not from the provider).
- Fingerprinting (use a script blocker, and a browser that has never logged into your own accounts).
- Identity (use a sock puppet, a fake persona with a photo that cannot be traced, e.g. AI generated).

### Behavioral OPSEC (Human Factors)

Technology does not matter if human error occurs.
- Avoid Cross-Contamination (never log into a personal account inside your investigation VM, one cookie can link your real identity to your sock puppet).
- Physical Separation (do not conduct investigations on your personal devices).
- Copy/Paste Discipline (ensure you do no accidentally paste a personal URL or password into a research window).

# Lecture 6 Computer Networks (part 1)

## Network Equipment

- LAN switch: frames to the addressed port.
- Router: between networks.
- Home router: switch + AP + router + NAT + firewall.

## Packet Switching

Data is delivered via packet switching. Packets may take any path, the receiver reassembles them.

## Identity & Addressing

### Problem: How do we identify a device among billions?

- LAN: MAC address (physical, hardcoded on the NIC).
- Internet: IP address (logical, routable across the internet).
- Application: domain names (readable, and mapped to IP addresses by DNS).

### Potential Attacks

- Spoofing: faking the source address in a packet.
- Attacks on the mappings between addresses: ARP poisoning, DNS cache poinsoning, ...

## Finding the Path

### Problem: How does a packet know which wire leads to the destination?

- Layer 2 (LAN): the switch's MAC table, broadcast, default gateway.
- Layer 3 (Internet): routers keep routing tables, next hop per destination, built by protocols such as BGP.

### Potential Attacks

- Overloading the switch, until it falls back to broadcast.
- Attacking the protocols that build the table, e.g. BGP hijacking.

## Application Multiplexing

### Problem: Which application gets the data once it arrives?

- Ports: 0-1023 well known (HTTP 80, SSH 22), higher numbers ephemeral, one per client connection.
- Socket: IP address + port = one connection.

### Security Context: Attack Surface

Every open port is a potential entry point (port scanning - nmap).

## Communication Language: What is a Protocol?

- Definition: the rules for the format, order and timing of the messages two entities exchange, and the bahavior expected of each.
- Components: syntax (format), semantics (meaning), timing (speed, timeouts), expected behavior (what comes next).

### Security Context:  Protocol vs. Reality

Vulnerabilites arise when the implementation assumes that the other side follows the protocol.

## Physical + (Data) Link Layer

### Physical Layer Functions

- Transmitting and receiving bits over a physical medium.
- Synchronization between sender and receiver clocks.
- Encoding & signaling: how bits are represented (+5V vs 0V, light pulses, RF waves).

### Physical Layer: Security Context

- Wiretapping: copper radiates, so it can be tapped without cutting the wire.
- Jamming: denial of servce against the medium (common on wireless).
- Rouge devices: anything plugged into a wall port is inside the firewall.
- Rule #1: physical access beats every software control.

### Link Layer Functions

Node-to-Node delivery on the same network.
- Framing: determining the start and end of packets in the bit stream.
- Error detection and correction: deal with transmission errors.
- Medium access control: who gets to transmit when?
- Flow control: don't send faster than the receiver can handle.
- Provide an interface to the Network Layer that is (somewhat) independent of type of physical link.

### Link Layer Protocols

- Ethernet (802.3): wired LANs. Shared medium with collision detection (CSMA/CD), in practice point-to-point through switches.
- Wi-Fi (802.11): shared medium, every packet broadcast to everyone in range, collision avoidance (CSMA/CA).
- Bluetooth (802.15.1): personal area network, master/slave with frequency hopping (FHSS) against interference.
- USB: host-controlled polling - a device speaks only when the host asks.
- ARP: maps an IP address to a MAC address on the local link by asking everyone.

## Layer 2 Vulnerabilities

### Wired Networks

ARP Poisoning -> Man-in-the-Middle
- Mechanism: unsolicited ARP replies - "I am the router", "I am the victim".
- Result: traffic now floods through the attacker, who can read and modify it.

MAC Flooding
- Mechanism: thousands of random fake MAC addresses per second.
- Result: the table fills, the switch fails open and broadcasts everything to every port.

### Bluetooth

Each of these is an implementation bug, due to the design.
- Economy of Mechanism: two stacks (Classic, LE) and dozens of profiles, so the attack surface is a pruduct of optional features.
- Complete Mediation: a pairing outlives the session, so one trust decision is permanent.
- Fal-Safe Defaults: security is negotiated, not required.
- Least Privilege: trust is per device, not per capability (a paired speaker can claim to be a keyboard).

### Rogue Access

A rogue access point listens for client probe requests and answers them. Clients join it, and the attacker can then:
- Capture packets: all unencrypted traffic.
- Spoof DNS: resolve known websites to a fake login page.
- Show a captive portal: "Login to Free Wi-Fi" to collect credentials.

### Deauthentication

Deauthentication/Jamming (Dos)
- Mechanism: spoofed "deauth" management frames disconnect clients from the real access point.
- Goal: disruption, or forcing a reconnect to capture the handshake for offline cracking.

### Physical

Physical Interface Trust (e.g., BadUSB)
- Mechanism: A USB flash drive masquerading as a Human Interface Device (keyboard).
- Result: OS trusts keystrokes implicitly, allows instant script execution.

## Defending Layer 2

- MAC flooding: port security (cap the MAC addresses a port may learn, so the table cannot be flushed)
- ARP poisoning: dynamic ARP inspection, or static ARP entries on the hosts that matter.
- A rogue device on a wall port: the port authenticates the device before it gets a network.
- BadUSB: no software control exists, disable the port or trust only your own cables.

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
