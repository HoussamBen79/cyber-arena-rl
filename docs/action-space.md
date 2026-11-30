🔴 Red Agent (Attacks)
Network Disruption (Stage 2/4)

Shutdown Link: Takes down a standard network interface.
MAC Flooding: Overwhelms switch CAM tables, forcing them to broadcast all frames and causing a broadcast storm.
ARP Poisoning: Redirects traffic by spoofing ARP tables (Man-in-the-Middle).
DDoS Simulation: Saturates a router with traffic, causing massive packet loss.
CPU Exhaustion: Sends complex packets to max out a device's CPU.
VLAN Hopping: Uses double-tagging to jump out of an isolated VLAN.
STP Attack: Manipulates Spanning Tree Protocol to become the root bridge and control network flow.
Shutdown Core Link: Takes down a high-value core uplink.
DDoS Core Router: Overwhelms the central core router (huge network-wide impact).
Reconnaissance (Stage 1)

Port Scan: Probes for open ports (very stealthy).
Topology Mapping: Learns the layout of the network via ICMP/SNMP sweeps.
Traffic Sniffing: Passively intercepts packets to observe traffic patterns.
Credential Theft: Captures credentials from unencrypted intercepted traffic.
Persistence & Intrusion (Stage 3/4)

Backdoor Creation: Installs a persistent access point that survives interface resets.
Config Tampering: Maliciously modifies routing tables or ACLs on a device.
Lateral Movement: Pivots from one compromised device to adjacent ones.
Firewall Bypass: Exploits misconfigurations to tunnel through the firewall node.
VLAN Pivot: Takes full routing control after successfully hopping VLANs.
🔵 Blue Agent (Defenses)
Immediate Response

Port Isolation: Instantly quarantines a port to stop MAC floods or VLAN hops.
MAC Blacklisting: Blocks the specific MAC addresses causing an ARP or MAC flood.
Rate Limiting: Throttles traffic on links actively under DDoS.
ICMP Blocking: Drops flood ping traffic.
Firewall Rule Update: Pushes new ACL rules to block Firewall Bypass or VLAN Pivot traffic.
STP Guard Activation: Enables BPDU/Root guard to block STP attacks.
ARP Inspection Enable: Validates ARP packets to stop ARP poisoning.
Recovery

Restore Link: Brings a standard downed interface back online.
Traffic Rerouting: Redirects traffic through backup paths around downed links.
VLAN Reassignment: Moves devices back to secure VLANs after a hopping attack.
Config Restoration: Pushes a known-good baseline config to fix tampering and backdoors.
Failover Activation: Switches to redundant core links if the primary core is attacked.
Full Network Lockdown: Emergency isolation of an entire network segment to wipe active persistence.
Proactive & Intelligent

Honeypot Deployment: Sets up a fake target. If Red scans or sniffs it, Red is trapped and receives a massive penalty.
Anomaly Detection Alert: Investigates elevated Isolation Forest scores to proactively detect stealthy attacks.
Dynamic ACL: Automatically creates access control rules based on learned attack patterns.
Traffic Baselining: Compares current traffic to a baseline to flag deviations early.
IDS Alert Response: Investigates and counters Recon and Lateral Movement automatically based on simulated IDS alerts.
