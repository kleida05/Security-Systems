# Security Systems 

Coursework on applied security, covering cryptography, access control, web attacks, network monitoring, firewalls, and intrusion detection. The projects use C and Bash on Linux.

Developed for the course HRY 413 at the School of ECE, Technical University of Crete (Fall 2023).

The sections below describe the goal of each assignment and the topics it covers. The code is student work and some parts are incomplete or do not cover the full specification.

## Projects

### 1. Diffie-Hellman & RSA

**Goal:** build two command-line tools in C, one for key exchange and one for public-key encryption, and study how the algorithms work internally.

- Diffie-Hellman key exchange between two users who agree on a shared secret over a public channel
- RSA key-pair generation from two large primes, using the GMP library
- File encryption and decryption with the public and private keys
- Effect of key length on encryption and decryption time

### 2. Access Control Logging

**Goal:** build a logging system that records file activity, and a monitoring tool that looks for suspicious users.

- Shared library in C that overrides `fopen` and `fwrite` through `LD_PRELOAD`
- Log entries with user ID, file path, date, time, access type, denied flag, and file hash
- Detection of users who tried to access more than 7 different files without permission
- Report of how many times each user modified a given file, based on changes in its hash
- Test program that creates the conditions the monitor searches for

### 3. Code Injection Attacks on the Web

**Goal:** find and exploit the weaknesses of a deliberately vulnerable web application provided by the course.

- Login bypass with SQL injection
- DOM-based XSS through the URL fragment, which the page wrote into the HTML without checks
- Reflected XSS through the password field of the login form
- Data extraction from another database table with a `UNION`-based SQL injection
- Administrator access with the extracted credentials

These attacks are possible when user input is placed directly into SQL queries and HTML. Parameterized queries, output encoding, and hashed passwords prevent them or limit their impact.

### 4. Network Traffic Monitoring

**Goal:** build a packet analyzer in C with the `libpcap` library.

- Live capture from a network interface and offline reading of pcap files
- Decoding of TCP and UDP packets over IPv4 and IPv6
- Output of IP addresses, ports, protocol, header length, and payload length
- Detection of retransmitted TCP packets
- Traffic filter given by the user
- Final statistics for network flows, packets, and bytes per protocol

### 5. Ad Blocking with iptables

**Goal:** write a Bash script that blocks advertising domains with firewall rules.

- Resolution of domain names to IP addresses through DNS queries
- `REJECT` rules created from a list of domains or a list of IP addresses
- Options to save, load, list, and reset the rules

### 6. Intrusion Detection with Snort

**Goal:** write custom Snort rules and test them on recorded network traffic.

- Detection of ICMP connection attempts
- Search for packets that contain the string `hello`
- Report of traffic between non-root ports (above 1024)
- Detection of SSH brute force attacks, defined as 10 attempts within 10 minutes
- Use of the Snort community rules to look for known malicious traffic

## Technologies & Concepts

- **Languages:** C, Bash, SQL, JavaScript
- **Libraries and tools:** GMP, OpenSSL, libpcap, iptables, Snort
- **Concepts:** public-key cryptography, access control, file integrity, SQL injection, cross-site scripting, packet analysis, firewalls, intrusion detection
