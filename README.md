# Active Directory Practice Home Lab

A small Windows domain built in VirtualBox to practise first-line support tasks:
managing users, groups and passwords, and joining a client to a domain.

## Goal
To learn key service desk skills such as account management, 
group access, and domain-joined clients.

## Status
In Progress: DC01 promoted, DNS clean-up and client VM next.

## Environment
| Item | Detail |
|------|--------|
| Host | Windows 11 Home PC, 16 GB RAM |
| Hypervisor | VirtualBox (version 7.2.22) |
| Server VM | Windows Server 2025, 2 vCPU, 4 GB RAM, 50 GB storage |
| Client VM | Windows 11, 2 vCPU, 4 GB RAM, 50 GB storage |
| Domain | lab.maxbennett.dev |
| Network | VirtualBox Internal Network (172.16.1.0/24) (+ NAT on server) |

## VM Details
| Detail | Server | Client |
|--------|--------|--------|
| Hostname | DC01 | - |
| Address | 172.16.1.2 | - |

## Build notes
1. Installed VirtualBox, created DC01, installed Windows Server from the evaluation ISO
2. Renamed the server, configured the static IP and the LAB network adapter
3. Installed the AD DS role, promoted to a domain controller, confirmed login as LAB\Administrator (LAB adapter and LAB NetBIOS names are unrelated)

Screenshots are in `screenshots/`.

## Scenarios
Support-style tasks I carried out, with steps and how I verified them:


Planned tasks:
- Password reset
- Group membership change

## Scripts
PowerShell scripts used in the lab live in `scripts/`.

## Problems I hit and how I fixed them
### 1. VirtualBox installer showed warning for missing Python dependencies
- **Symptom:** Installer warned that the Python bindings component needed Python core and pywin32.
- **Cause:** The Python bindings are an optional component for scripting VirtualBox. Not needed for this project.
- **Resolution:** Completed the install by skipping the optional bindings.
- **Verification:** VirtualBox installed and launched without errors.
- **Status:** Not a fault. Skipped the component.

### 2. Ctrl+Alt+Del captured by the host PC
- **Symptom:** Windows Server requires Ctrl+Alt+Del to unlock. Could not unlock because key combination could not pass through to VM from host PC
- **Cause:** Host PC was intercepting the Ctrl+Alt+Del combination to open the Windows security Screen
- **Resolution:** Worked out how to access the virtual keyboard inside the VM, this allowed the key combination to be pressed and access to the VM (Input -> Keyboard -> soft keyboard). Upon further research the host key can be used to stop host PC from intercepting keys (Right Ctrl). VirtualBox also has an integrated Ctrl+Alt+Del key (Input -> Keyboard -> Insert Ctrl-Alt-Del).
- **Verification:** VM desktop loads completely. 
- **Status:** Resolved.

### 3. Lab requires two network adapters, only one visible in Windows
- **Symptom:** Only one adapter visible in ncpa.cpl (NAT). Internal adapter missing.
- **Cause:** Adapter 2 was not enabled in VirtualBox VM settings.
- **Resolution:** Shut down the VM and enabled the correct adapters.
- **Verification:** Two adapters visible in ncpa.cpl. the new one showing a 169.254.x.x address.
- **Status:** Resolved.

### 4. Wrong subnet mask was auto-filled
- **Symptom:** Windows auto-filled the subnet mask to 255.255.0.0 when setting up the network.
- **Cause:** Windows auto-fills a default mask based on the first number of the address, and for 172.16.x.x that's /16. However this mistake was not spotted until the settings were reviewed.
- **Resolution:** I changed the subnet mask to 255.255.255.0 because I wanted a /24.
- **Verification:** ipconfig shows the subnet mask as 255.255.255.0
- **Status:** Resolved.

## What I'd do next
