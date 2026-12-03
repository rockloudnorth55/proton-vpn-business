<h1 align="center">Proton VPN Business - Secure Team Networking for Windows 10/11</h1>

<p align="center"><i>Proton VPN Business is a business VPN client from Proton that connects Windows machines to protected networks while giving administrators a console for managing a whole team. It is built for companies running remote and hybrid workforces who need private gateways and centralized access control.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1668b0?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Proton VPN Business on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://rockloudnorth55.github.io/proton-vpn-business/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Proton VPN Business

Proton VPN Business is a corporate VPN client and access management product from Proton, the Swiss company behind Proton Mail and Proton Drive. Unlike consumer VPN apps that focus on anonymous browsing, it adds an admin console where one person can create accounts, assign permissions, and revoke access for the whole organization. It also supports dedicated server gateways that are reserved for your company alone rather than shared with other subscribers.

The program was built for teams whose employees work from home, from coworking spaces, or from branch offices and still need to reach internal file shares, intranet sites, and development servers. On Windows it runs as a background client that installs a virtual network adapter, can start with the system, and connects through either WireGuard or OpenVPN depending on what your network team prefers. It sits quietly alongside tools like Microsoft Teams and OneDrive, handling only the encrypted tunnel and leaving file syncing and communication to those other programs.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 (64-bit) |
| CPU | 1 GHz dual-core | 2 GHz quad-core or better |
| RAM | 4 GB | 8 GB or more |
| Network | Any internet connection | Stable broadband, 25 Mbps or faster |
| Storage | 200 MB free disk space | 500 MB free disk space |
| Account | Proton VPN Business seat on a team plan | Business plan with dedicated gateway option |

## What It Does

* Establishes an encrypted tunnel between the Windows machine and a Proton or company-owned VPN gateway.
* Connects automatically at startup or on demand, reconnecting when the network drops.
* Routes traffic through dedicated gateways reserved for the organization when the plan includes them.
* Switches between WireGuard and OpenVPN protocols from the connection settings.
* Applies per-app split tunneling so specific programs bypass or use the tunnel.
* Enables a kill switch that blocks internet traffic if the tunnel fails.
* Syncs team membership, roles, and access permissions from the admin console to each client.

## Why It's Useful

When a colleague opens a shared drive from a hotel network, that traffic would normally travel in the clear and could be inspected on the local Wi-Fi. With the client connected, the files travel through an encrypted tunnel to a company gateway and never appear on the untrusted network. The same applies to logging into an internal admin panel or pushing code to a private Git server.

For the person who manages IT, the admin console replaces the old routine of emailing configuration files to each new hire. An account is created in the console, the employee installs the client on their Windows laptop, and access is live within minutes. If someone leaves the company, their seat is removed and the tunnel stops working on the next connection attempt, without anyone having to chase down a laptop.

Dedicated gateways solve a subtler problem: shared VPN endpoints can be slow at peak hours and their IP addresses are sometimes blocked by strict services. A reserved gateway gives a team its own exit point, which keeps throughput steadier and makes it easier to allowlist the company's traffic on third-party platforms.

## Getting Started

1. Download the installer from the Proton VPN Business dashboard and run it, approving the Windows UAC prompt when it appears.
2. Sign in with the work account that your administrator created for you, then complete two-factor authentication if your organization requires it.
3. Open Settings > Connection and pick WireGuard if your network team has not specified a protocol.
4. Click the large Connect button on the main screen and choose a gateway from the list, or let the client pick the fastest one.
5. Visit an internal site or shared drive to confirm the tunnel is carrying your traffic, and check that the status indicator on the main window shows Connected.

## Common Tasks

**Connect to a dedicated gateway.** Open the server list from the main window, switch to the Dedicated tab, and select the gateway assigned to your team. Press Connect and the client remembers that choice for the next session.

**Exclude one application from the tunnel.** Go to Settings > Split Tunneling, enable it, and add the program's executable to the exclusion list. That program then uses your normal connection while everything else stays inside the VPN.

**Invite a new team member.** Open the admin console in a browser, go to the Users section, click Add User, and enter the person's work email. They receive an invitation, and their seat appears in the console as soon as they accept.

**Check who is currently connected.** In the admin console, open the Sessions or Activity view to see active connections, their gateways, and timestamps. This helps confirm that a departing employee's access has stopped.

## FAQ

### Does Proton VPN Business replace a traditional firewall?

No. It encrypts traffic and controls who can reach company gateways, but it does not inspect packets, filter web content, or enforce endpoint policies. Most organizations run it alongside their existing firewall rather than instead of one.

### Can administrators see which websites employees visit?

The service is built around privacy, and Proton states that it does not log browsing activity. Administrators can see connection metadata such as when a seat connected and to which gateway, but not the contents of traffic.

### What happens if the VPN connection drops mid-session?

If the kill switch is enabled, the client blocks internet access until the tunnel comes back, so internal data is not exposed on an untrusted network. Without the kill switch, normal traffic resumes over the local connection while the client retries.

### Can I use the same account on more than one Windows PC?

Each Business seat is meant for one person, but that person can typically sign in on a limited number of devices depending on the plan. Check the seat count in the admin console if you need to add a second machine.

## Notes

Proton VPN Business is a product of Proton AG, and Proton VPN is a trademark of that company. Windows is a trademark of Microsoft Corporation. This page describes the Windows client for informational purposes and is not an official Proton publication.