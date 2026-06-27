# Day 4 — MAC Spoofing & Access Control Bypass

## Objective
Simulate bypassing MAC-based access control using macchanger on Kali Linux.

## Tools Used
- Kali Linux (VMware), macchanger, ifconfig, Wireshark

## What is MAC Spoofing?
MAC spoofing changes a device's hardware address to impersonate another device.
Used by attackers to bypass MAC-based network filters and evade monitoring.

## Steps Performed

### 1. Check Original MAC
```bash
ip link show eth0
sudo macchanger -s eth0
```

### 2. Monitor Live (Terminal 1)
```bash
sudo watch -n 2 ip link show eth0
```

### 3. Spoof MAC (Terminal 2)
```bash
sudo ifconfig eth0 down
sudo macchanger -m AA:BB:CC:DD:EE:FF eth0
sudo ifconfig eth0 up
```

### 4. Verify Change
```bash
sudo macchanger -s eth0
```

### 5. Restore Original
```bash
sudo ifconfig eth0 down
sudo macchanger -p eth0
sudo ifconfig eth0 up
```

## Observations
- MAC changed successfully and reflected live in Terminal 1
- Spoofed MAC would pass any MAC-based whitelist filter
- Restoration with `-p` flag returned hardware MAC cleanly

## Ethical Implications
- MAC spoofing on unauthorized networks is illegal
- MAC filtering alone is not a reliable access control mechanism
- Should be combined with 802.1X port-based authentication
- Lab performed in isolated environment for educational purposes only