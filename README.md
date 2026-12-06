# EVE-NG Network Automation Lab

## Overview

This project demonstrates network automation using Ansible,
Arista EOS, and Git-based version control in an EVE-NG lab.

The objective is to automate network device operations,
validate connectivity, and build a reusable foundation
for routing configuration management.

## Lab Topology

The lab contains five Arista EOS devices:

- DC1-BR
- DC-Core
- Remote Site
- Equinix Cloud Router
- AWS US-East-1

### Network Connections

- DC1-BR connects to DC-Core.
- DC-Core connects to the Remote Site.
- DC-Core connects to the Equinix Cloud Router.
- Equinix Cloud Router connects to AWS US-East-1.

Management connectivity is provided through the EVE-NG
management network.

## Technologies

- EVE-NG
- Arista vEOS
- Ansible
- Ansible Arista EOS Collection
- Git and GitHub
- YAML

## Current Automation

- Inventory management for five Arista devices.
- Secure credential management using Ansible Vault.
- Device connectivity validation.
- Automated collection of hostname, EOS version,
  and interface status.

## Project Structure

```text
network-automation-lab/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   └── group_vars/
│       └── arista.yml.example
├── playbooks/
│   └── check_connectivity.yml
├── requirements.yml
└── README.md
