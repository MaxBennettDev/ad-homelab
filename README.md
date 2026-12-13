# Active Directory Practice Home Lab

A small Windows domain built in VirtualBox to practise first-line support tasks:
managing users, groups and passwords, and joining a client to a domain.

## Goal
What I wanted to learn and why (service desk skills: account management,
group access, domain-joined clients).

## Environment
| Item | Detail |
|------|--------|
| Host | Windows 11 Home PC, 16 GB RAM |
| Hypervisor | VirtualBox (version) |
| Server VM | Windows Server (version), 2 vCPU, 4 GB RAM |
| Client VM | Windows (version), 2 vCPU, 4 GB RAM |
| Domain | (e.g. lab.local) |
| Network | VirtualBox Internal Network (+ NAT on server) |

## Build notes
1. Creating the VMs
2. Installing AD DS and promoting the domain controller
3. Creating users and groups
4. Joining the client to the domain

Screenshots are in `screenshots/`.

## Scenarios
Real support-style tasks I carried out, with steps and how I verified them:
- Password reset
- Group membership change

## Scripts
PowerShell scripts used in the lab live in `scripts/`.

## Problems I hit and how I fixed them

## What I'd do next
