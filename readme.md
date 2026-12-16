# Raspberry Pi Homelab - Pi-hole + Unbound

## Overview
This project documents the setup of a Raspberry Pi 5, starting from a
containerized Pi-hole and Unbound DNS stack and growing into a broader
homelab: network segmentation with a zone-based firewall, a reverse proxy,
automated backups, a dedicated Windows Server identity lab, and ~20
containerized services in total.

## About / Background
This homelab doubles as hands-on practice tied to an ongoing IT
certification path. Currently held: **CompTIA A+, Network+, Security+,
Cloud+**, **LPI Linux Essentials**, **AWS Certified Cloud Practitioner**,
**ITIL 4 Foundations**, **Microsoft AZ-900 (Azure Fundamentals)**, and a
**BSIT degree from Western Governors University**. Currently in progress:
**SC-300 (Identity and Access Administrator)**, studied alongside
hands-on labs; the dedicated Windows Server/Active Directory identity
lab documented here, plus a Hyper-V domain lab and a Microsoft Entra
tenant, so the material gets practiced for real, not just learned from
theory alone.

## Features
- NVMe boot configuration
- SSH key-based authentication
- Docker + Portainer container platform (~20 services)
- Pi-hole DNS filtering with DHCP, Unbound recursive DNS resolver, extended to mobile devices away from home over Tailscale
- VLAN segmentation with a zone-based firewall (UniFi)
- Reverse proxy with friendly internal hostnames (nginx-proxy-manager)
- Automated, encrypted, multi-destination backups (Duplicati): a separate
  external disk plus offsite OneDrive, with a restore test and a mount watchdog
- Secrets management and public-exposure review
- Monitoring and alerting (Uptime Kuma, Glances), including a push-style
  watchdog for the backup disk
- Dedicated Windows Server identity lab (AD DS, VLAN-isolated)
- Hybrid identity lab: on-prem Active Directory synced to Microsoft Entra ID (Entra Connect, password hash sync, verified custom domain, scoped OU)
- Single sign-on for a self-hosted app with Microsoft Entra ID (OIDC, app registration, enterprise app assignment)

## Documentation

**Hardware & OS**
- 01-hardware.md
- 02-nvme.md

**Access & Security**
- 03-ssh.md
- 09-secrets-hygiene.md

**Networking**
- 04-network.md
- 08-vlan-segmentation.md
- 10-reverse-proxy-fqdns.md
- 11-wan-troubleshooting.md
- 12-wifi-rf-troubleshooting.md

**Platform & Services**
- 05-docker.md
- 06-dns.md

**Backups**
- 07-backups.md

**Monitoring**
- 13-monitoring.md

**Identity Lab**
- 14-identity-lab-addds.md
- 15-entra-sso-immich.md