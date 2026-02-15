# Deployment Guide: Arista ZTP with Containerlab

Follow these steps to deploy the ZTP lab and see Zero Touch Provisioning in action.

## Prerequisites

- **Containerlab** installed on your Linux host.
- **Docker** installed and running.
- **Arista cEOS image** (e.g., `ceos:4.32.9M`) imported into Docker.

## Step 1: Build the ZTP Server Image

First, we need to create the Docker image for our ZTP server which will handle DHCP and HTTP requests.

```bash
# Navigate to the project directory
cd ztp

# Run the build script
bash docker-build-ztp-server.sh
```

## Step 2: Deploy the Lab

Use Containerlab to spin up the topology.

```bash
containerlab deploy -t ztp-ceos.yaml
```

> [!NOTE]
> The switches (`sw1`, `sw2`) will start and immediately begin searching for a DHCP server to start the ZTP process.

## Step 3: Monitor the ZTP Process

You can watch the logs of the `ztp-server` to see the DHCP requests and HTTP downloads.

```bash
docker logs -f clab-ztp-ceos-ztp-server
```

You should see logs indicating DHCP DISCOVER/OFFER and GET requests for `/bootstrap` and `/configs/generic.cfg`.

## Step 4: Verify Provisioning

Once the process is complete, log in to one of the switches to verify the configuration was applied.

```bash
# Connect to sw1
docker exec -it sw1 Cli

# Check the hostname and configuration
show hostname
show running-config
```

If successful, the hostname should be `ZTP-DEVICE` as defined in `ztp-data/configs/generic.cfg`.

## Troubleshooting

- **No DHCP IP**: Ensure the `mgmt-sw` is configured correctly. It must have VLAN 10 created and all interfaces (eth1, eth2, eth3) assigned to it.
- **Connection Refused**: Ensure the ZTP server is running and the IP `192.168.100.1` is reachable from the switches.
- **ZTP Failed**: You can check the ZTP status on the switch using `show ztp status`.

## Cleaning Up

To tear down the lab and remove the containers:

```bash
containerlab destroy -t ztp-ceos.yaml
```
