# VPP Setup Guide: Two VMs with Optical Link & MPLS Ready

## Overview
This guide covers setting up VPP (Vector Packet Processing) on two VMs connected via optical link, with configuration for future MPLS operations.

**VM Configuration:**
- VM1: 10.3.12.78
- VM2: 10.3.12.57

---

## Part 1: VPP Installation (Both VMs)

### Step 1.1: Remove Previous VPP Configurations and Installations

```bash
# Stop VPP service if running
sudo systemctl stop vpp

# Remove existing VPP installation
sudo apt-get remove --purge vpp vpp-plugin-* vpp-dev vpp-api-python -y
sudo apt-get autoremove -y

# Clean up configuration files
sudo rm -rf /etc/vpp/*
sudo rm -rf /var/log/vpp/*
sudo rm -rf /run/vpp/*

# Remove startup configuration
sudo rm -f /etc/vpp/startup.conf
```

### Step 1.2: Install VPP with MPLS Support

```bash
# Update system packages
sudo apt-get update

# Install prerequisites
sudo apt-get install -y curl gnupg lsb-release software-properties-common

# Add FD.io repository (official VPP repo)
curl -s https://packagecloud.io/install/repositories/fdio/release/script.deb.sh | sudo bash

# Install VPP packages (including MPLS support)
sudo apt-get install -y vpp vpp-plugin-core vpp-plugin-dpdk vpp-dev

# Verify installation
vpp -version
```

### Step 1.3: Identify Network Interfaces

```bash
# List all network interfaces
ip link show

# Identify your optical link interface (likely eth1, ens34, enp0s8, etc.)
# Note down the interface name - you'll need this
```

**Important:** Identify which interface connects to the optical link. Common names:
- `eth1`, `eth2` for traditional naming
- `ens33`, `ens34`, `enp0s8` for predictable naming

---

## Part 2: VPP Configuration (Per VM)

### Step 2.1: Configure VPP Startup (VM1 - 10.3.12.78)

Create/edit `/etc/vpp/startup.conf`:

```bash
sudo nano /etc/vpp/startup.conf
```

**Startup Configuration for VM1:**

```
unix {
  nodaemon
  log /var/log/vpp/vpp.log
  full-coredump
  cli-listen /run/vpp/cli.sock
  gid vpp
  startup-config /etc/vpp/vpp-init.conf
}

api-trace {
  on
}

api-segment {
  gid vpp
}

socksvr {
  default
}

cpu {
  main-core 0
  corelist-workers 1
}

dpdk {
  # Disable DPDK if using standard interfaces
  no-pci
}

plugins {
  plugin default { enable }
  plugin dpdk_plugin.so { disable }
}
```

### Step 2.2: Configure VPP Startup (VM2 - 10.3.12.57)

Same configuration as VM1 - use the same `startup.conf` content above.

### Step 2.3: Create VPP Initialization Script

**For VM1 (10.3.12.78):**

Create `/etc/vpp/vpp-init.conf`:

```bash
sudo nano /etc/vpp/vpp-init.conf
```

```
comment { VM1 - 10.3.12.78 Initialization }

comment { Set interface to VPP control - REPLACE 'eth1' with your optical interface }
set interface state GigabitEthernet0/0/0 up

comment { Assign IP address to VPP interface }
set interface ip address GigabitEthernet0/0/0 192.168.100.1/24

comment { Enable MPLS on interface - for future use }
mpls tunnel add via 192.168.100.2 GigabitEthernet0/0/0 out-label 100

comment { Enable IP forwarding }
ip route add 192.168.200.0/24 via 192.168.100.2
```

**For VM2 (10.3.12.57):**

Create `/etc/vpp/vpp-init.conf`:

```bash
sudo nano /etc/vpp/vpp-init.conf
```

```
comment { VM2 - 10.3.12.57 Initialization }

comment { Set interface to VPP control - REPLACE 'eth1' with your optical interface }
set interface state GigabitEthernet0/0/0 up

comment { Assign IP address to VPP interface }
set interface ip address GigabitEthernet0/0/0 192.168.100.2/24

comment { Enable MPLS on interface - for future use }
mpls tunnel add via 192.168.100.1 GigabitEthernet0/0/0 out-label 200

comment { Enable IP forwarding }
ip route add 192.168.200.0/24 via 192.168.100.1
```

---

## Part 3: VPP Interface Binding

### Step 3.1: Bind Physical Interface to VPP

VPP needs to take control of the physical interface. You have two options:

**Option A: Using AF_PACKET (Recommended for VM setup)**

This keeps the Linux kernel interface but allows VPP to use it.

```bash
# Start VPP
sudo systemctl start vpp

# Enter VPP CLI
sudo vppctl

# Create AF_PACKET interface (replace 'eth1' with your optical interface)
create host-interface name eth1

# Verify interface created
show hardware-interfaces
```

**Option B: Using DPDK (For better performance)**

This requires binding the interface to DPDK drivers:

```bash
# Install DPDK tools
sudo apt-get install -y dpdk-dev dpdk

# Unbind interface from kernel (replace eth1)
sudo dpdk-devbind.py --unbind eth1

# Bind to DPDK (vfio-pci or igb_uio)
sudo modprobe vfio-pci
sudo dpdk-devbind.py --bind=vfio-pci eth1
```

---

## Part 4: Manual VPP Configuration (Inside VPP CLI)

### Step 4.1: Start VPP and Enter CLI

```bash
# Start VPP service
sudo systemctl start vpp
sudo systemctl enable vpp

# Enter VPP CLI
sudo vppctl
```

### Step 4.2: Manual Configuration - VM1 (10.3.12.78)

**Inside VPP CLI:**

```
# Clear any existing configuration
clear interfaces
clear ip arp
clear mpls

# Create host interface for optical link (replace 'eth1')
create host-interface name eth1

# The interface will appear as 'host-eth1'
# Set interface up
set interface state host-eth1 up

# Assign IP address
set interface ip address host-eth1 192.168.100.1/24

# Enable MPLS on interface (preparing for future)
set interface mpls host-eth1 enable

# Verify configuration
show interface
show interface address
show mpls interface
```

### Step 4.3: Manual Configuration - VM2 (10.3.12.57)

**Inside VPP CLI:**

```
# Clear any existing configuration
clear interfaces
clear ip arp
clear mpls

# Create host interface for optical link (replace 'eth1')
create host-interface name eth1

# Set interface up
set interface state host-eth1 up

# Assign IP address
set interface ip address host-eth1 192.168.100.2/24

# Enable MPLS on interface (preparing for future)
set interface mpls host-eth1 enable

# Verify configuration
show interface
show interface address
show mpls interface
```

---

## Part 5: Testing Connectivity Inside VPP

### Step 5.1: Ping from VM1 to VM2 (Inside VPP)

**On VM1 VPP CLI:**

```
# Ping VM2 from VPP
ping 192.168.100.2

# Expected output:
# 64 bytes from 192.168.100.2: icmp_seq=1 ttl=64 time=X ms
```

### Step 5.2: Ping from VM2 to VM1 (Inside VPP)

**On VM2 VPP CLI:**

```
# Ping VM1 from VPP
ping 192.168.100.1

# Expected output:
# 64 bytes from 192.168.100.1: icmp_seq=1 ttl=64 time=X ms
```

### Step 5.3: Troubleshooting Ping Issues

If ping doesn't work:

```
# Check interface status
show interface

# Check interface addresses
show interface address

# Check ARP entries
show ip neighbors

# Manually add ARP entry if needed (on VM1)
set ip neighbor host-eth1 192.168.100.2 <MAC_ADDRESS_OF_VM2_eth1>

# Check packet statistics
show error
show runtime
```

---

## Part 6: MPLS Preparation

### Step 6.1: Enable MPLS Features (Both VMs)

**Inside VPP CLI:**

```
# Enable MPLS on interface (already done above)
set interface mpls host-eth1 enable

# Create MPLS table
mpls table add 0

# Verify MPLS is ready
show mpls interface
show mpls fib
```

### Step 6.2: Test MPLS Table Creation

```
# Create a test MPLS local label
mpls local-label add 100

# View MPLS labels
show mpls fib

# This confirms MPLS is ready for push/swap operations later
```

---

## Part 7: Saving Configuration

### Step 7.1: Save Current VPP Configuration

VPP configurations are lost on restart unless saved. Use startup config:

**Create persistent configuration script:**

```bash
# From VPP CLI, save current config
sudo vppctl show run > /etc/vpp/current-config.txt

# Review and clean up the config
sudo nano /etc/vpp/current-config.txt

# Copy relevant commands to vpp-init.conf
sudo nano /etc/vpp/vpp-init.conf
```

**Example vpp-init.conf for VM1:**

```
comment { VM1 VPP Configuration - 10.3.12.78 }

create host-interface name eth1
set interface state host-eth1 up
set interface ip address host-eth1 192.168.100.1/24
set interface mpls host-eth1 enable
mpls table add 0
```

---

## Part 8: Common VPP Commands Reference

### Basic Interface Commands

```
# Show all interfaces
show interface

# Show interface details
show hardware-interfaces

# Show IP addresses
show interface address

# Show interface statistics
show interface rx
show interface tx
```

### MPLS Commands (For Future Use)

```
# Show MPLS interfaces
show mpls interface

# Show MPLS FIB (Forwarding Information Base)
show mpls fib

# Show MPLS tunnels
show mpls tunnel

# Add MPLS label swap
mpls local-label add <label> eos via <next-hop> <interface> out-label <out-label>
```

### Debugging Commands

```
# Show errors
show error

# Show runtime statistics
show runtime

# Packet trace (for debugging)
trace add af-packet-input 10
show trace

# Clear trace
clear trace
```

---

## Part 9: Service Management

### Useful systemctl Commands

```bash
# Start VPP
sudo systemctl start vpp

# Stop VPP
sudo systemctl stop vpp

# Restart VPP
sudo systemctl restart vpp

# Enable VPP on boot
sudo systemctl enable vpp

# Check VPP status
sudo systemctl status vpp

# View VPP logs
sudo journalctl -u vpp -f
sudo tail -f /var/log/vpp/vpp.log
```

---

## Part 10: Complete Setup Checklist

### Pre-Installation Checklist
- [ ] Both VMs have Ubuntu/Debian installed
- [ ] Both VMs have optical link interface identified
- [ ] Both VMs can reach package repositories
- [ ] Previous VPP installations removed

### Installation Checklist (Per VM)
- [ ] FD.io repository added
- [ ] VPP packages installed
- [ ] VPP version verified
- [ ] startup.conf configured
- [ ] vpp-init.conf created

### Configuration Checklist (Per VM)
- [ ] VPP service started
- [ ] Physical interface bound to VPP
- [ ] Interface brought up in VPP
- [ ] IP address assigned
- [ ] MPLS enabled on interface

### Testing Checklist
- [ ] Ping works from VM1 to VM2 inside VPP
- [ ] Ping works from VM2 to VM1 inside VPP
- [ ] Interface statistics show packets
- [ ] MPLS tables created successfully

---

## Part 11: Quick Command Summary

### VM1 Setup (10.3.12.78)

```bash
# Installation
curl -s https://packagecloud.io/install/repositories/fdio/release/script.deb.sh | sudo bash
sudo apt-get install -y vpp vpp-plugin-core vpp-plugin-dpdk

# Start VPP
sudo systemctl start vpp

# Configure VPP
sudo vppctl
create host-interface name eth1
set interface state host-eth1 up
set interface ip address host-eth1 192.168.100.1/24
set interface mpls host-eth1 enable
mpls table add 0

# Test
ping 192.168.100.2
```

### VM2 Setup (10.3.12.57)

```bash
# Installation
curl -s https://packagecloud.io/install/repositories/fdio/release/script.deb.sh | sudo bash
sudo apt-get install -y vpp vpp-plugin-core vpp-plugin-dpdk

# Start VPP
sudo systemctl start vpp

# Configure VPP
sudo vppctl
create host-interface name eth1
set interface state host-eth1 up
set interface ip address host-eth1 192.168.100.2/24
set interface mpls host-eth1 enable
mpls table add 0

# Test
ping 192.168.100.1
```

---

## Part 12: Next Steps (MPLS Configuration - Later)

Once basic connectivity is working, you'll configure MPLS with:

1. **MPLS Label Push** - Add MPLS labels to packets
2. **MPLS Label Swap** - Swap labels at intermediate nodes
3. **MPLS Label Pop** - Remove labels at destination

These will be configured using commands like:
```
mpls local-label add <label> via <next-hop> <interface> out-label <label>
```

---

## Troubleshooting Guide

### Issue: Interface not showing in VPP

**Solution:**
```bash
# Check if interface exists in Linux
ip link show

# Verify interface name is correct
# Try creating with full path
create host-interface name eth1
```

### Issue: Ping not working

**Solution:**
```
# Check interface is up
show interface

# Check IP addresses
show interface address

# Check connectivity at Linux level first
# (from host OS, not VPP)
```

### Issue: VPP service won't start

**Solution:**
```bash
# Check logs
sudo journalctl -u vpp -n 50
sudo cat /var/log/vpp/vpp.log

# Check startup.conf syntax
sudo vpp -c /etc/vpp/startup.conf
```

### Issue: MPLS not enabled

**Solution:**
```
# Verify plugins loaded
show plugins

# Manually enable MPLS
set interface mpls <interface> enable
```

---

## Additional Resources

- **VPP Official Docs:** https://fd.io/docs/vpp/
- **VPP Wiki:** https://wiki.fd.io/view/VPP
- **MPLS in VPP:** https://fd.io/docs/vpp/master/usecases/mpls.html
- **VPP CLI Reference:** https://s3-docs.fd.io/vpp/

---

## Notes

1. **Replace `eth1`** with your actual optical interface name throughout
2. **IP addressing**: Using 192.168.100.x for VPP internal addressing (separate from host IPs 10.3.12.x)
3. **MPLS**: Currently prepared but not actively routing - will configure label push/swap later
4. **Performance**: AF_PACKET mode is sufficient for testing; switch to DPDK for production
5. **Persistence**: Always update vpp-init.conf to make configurations survive reboots

---

**Ready for MPLS!** Your VPP setup is now configured and ready for MPLS label operations.
