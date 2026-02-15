# Arista ZTP Example for Containerlab

This project provides a beginner-friendly example of **Zero Touch Provisioning (ZTP)** for Arista EOS switches using **Containerlab**. It's designed to help you understand how switches can automatically download and apply their configuration upon first boot.

## Overview

In this lab, we simulate a small network where two Arista switches (`sw1`, `sw2`) are provisioned by a central `ztp-server`. A management switch (`mgmt-sw`) acts as the connectivity hub for the provisioning process.

### Key Components

- **ztp-server**: A Linux container running `dnsmasq` (DHCP) and a Python HTTP server to host the bootstrap script and configurations.
- **mgmt-sw**: An Arista cEOS node that provides Layer 2 connectivity between the ZTP server and the switches being provisioned.
- **sw1 & sw2**: Arista cEOS nodes starting with no configuration (`suppress-startup-config: true`), triggering the ZTP process.

## Network Topology

The topology is defined in `ztp-ceos.yaml`. All nodes are connected to a management VLAN (VLAN 10) on the `mgmt-sw`.

```mermaid
graph TD
    subgraph Management Network
        ZTP["ztp-server (192.168.100.1)"]
        MSW["mgmt-sw"]
    end
    
    MSW --- ZTP
    MSW --- SW1["sw1 (ZTP)"]
    MSW --- SW2["sw2 (ZTP)"]
    SW1 --- SW2
```

## How ZTP Works in this Lab

1.  **Boot**: `sw1` and `sw2` boot up. Since they have no startup-config, they enter ZTP mode.
2.  **DHCP Request**: The switches send DHCP requests on their interfaces.
3.  **DHCP Offer**: The `ztp-server` (dnsmasq) responds with an IP address and **DHCP Option 67**, which points to a bootstrap URL: `http://192.168.100.1:8080/bootstrap`.
4.  **Bootstrap**: The switch downloads and executes the `bootstrap` Python script.
5.  **Config Download**: The bootstrap script fetches the final configuration (`generic.cfg`) from the server and saves it as `/mnt/flash/startup-config`.
6.  **Completion**: The switch applies the configuration and becomes operational.

## Files Structure

- `ztp-ceos.yaml`: Containerlab topology file.
- `Dockerfile`: Builds the `ztp-server` image. Necessary for fast boot.
- `dnsmasq.conf`: DHCP server configuration.
- `ztp-data/`:
    - `bootstrap`: The Python script executed by the switches.
    - `configs/`: Directory containing the switch configurations.

---

For detailed setup instructions, see the [Deployment Guide](DEPLOYMENT_GUIDE.md).
