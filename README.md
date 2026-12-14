# Active Directory Practice Home Lab

A small Windows domain built in VirtualBox to practise first-line support tasks:
managing users, groups and passwords, and joining a client to a domain.

## Goal
To learn key service desk skills such as account management, 
group access, and domain-joined clients.

## Status
In Progress: Server is built, AD DS is next

## Environment
| Item | Detail |
|------|--------|
| Host | Windows 11 Home PC, 16 GB RAM |
| Hypervisor | VirtualBox (version 7.2.22) |
| Server VM | Windows Server 2025, 2 vCPU, 4 GB RAM, 50 GB storage |
| Client VM | Windows 11, 2 vCPU, 4 GB RAM, 50 GB storage |
| Domain |  |
| Network | VirtualBox Internal Network (172.16.1.0/24) (+ NAT on server) |

## VM Details
| Detail | Server | Client |
|--------|--------|--------|
| Address | 172.16.1.2 |  |

## Build notes
1. Creating the VMs
2. Installing AD DS and promoting the domain controller
3. Creating users and groups
4. Joining the client to the domain

Screenshots are in `screenshots/`.

## Scenarios
Support-style tasks I carried out, with steps and how I verified them:


Planned tasks:
- Password reset
- Group membership change

## Scripts
PowerShell scripts used in the lab live in `scripts/`.

## Problems I hit and how I fixed them

## What I'd do next
