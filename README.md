# VNet-Based Multi-Tier Architecture

## Overview
This project deploys a three-tier architecture on Azure using VNet, subnets, VMs, and NSGs, automated with Azure CLI scripts.

## Prerequisites
- Azure CLI
- SSH client
- GitHub repository

## Deployment Instructions
1. Run `./personal.sh` to create VNet, subnets, VMs, and NSGs.
2. SSH into VMs to verify connectivity:
   - Web VM: `ping <app-vm-ip>`
   - App VM: `ping <db-vm-ip>`
3. Capture screenshots of NSG rules and ping results.
