<p align="center">
  <img src="assets/merlin-eye.png" width="96" height="96" alt="">
</p>

<h1 align="center">Merlin Zen Tools</h1>

<p align="center">
  A complete inventory of your XCP-ng infrastructure, in minutes
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="License: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-0078D6" alt="Platform: Windows x64">
  <img src="https://img.shields.io/badge/Xen%20Orchestra-read--only-2e7d32" alt="Xen Orchestra: read-only">
</p>

<p align="center">
  English | <a href="README.fr.md">Français</a>
</p>

Merlin Zen Tools (MZT) connects read-only to Xen Orchestra and inventories the XCP-ng pools it manages: VMs, hosts, storage, networks, snapshots, and backups. The result is an Excel workbook of more than 30 sheets, ready to filter, sort, and share. You can also export to CSV or JSON.

If you know RVTools for VMware vSphere, MZT follows the same philosophy: a free Windows tool that exports a complete inventory of your infrastructure to Excel. MZT brings it to XCP-ng, through Xen Orchestra.

- Free and open source, under the Apache 2.0 license. No account, no time limit, businesses included.
- Runs on Windows 10, 11, and Windows Server 2019 or later (x64). Nothing to install, no administrator rights.
- Read-only: MZT never changes anything in Xen Orchestra or in your pools.

## How it works

[![MZT in 30 seconds](assets/mzt-30s.jpg)](https://mzt.merlin-omnivision.com/Merlin-ZEN-Tools-30s.mp4)

[Watch MZT in 30 seconds](https://mzt.merlin-omnivision.com/Merlin-ZEN-Tools-30s.mp4): from an inventory request to an Excel workbook.

1. **Connect Xen Orchestra.** Enter your Xen Orchestra address and the access token of a read-only user. The token is kept in Windows Credential Manager.
2. **Run the inventory.** MZT queries the Xen Orchestra API read-only. Nothing is changed.
3. **Export.** To Excel, CSV, or JSON, from the app or the command line. Anonymize the export before you share it (names, IP addresses, users…).

## What's in the workbook

The first page sums up the infrastructure, and every problem is highlighted in color on the sheet that details it. The main sheets:

| Sheet | Content |
| --- | --- |
| Summary | Collection details, key figures, the most serious problems, anything that couldn't be collected, and the color legend. |
| VMs | Power state, operating system, guest tools, vCPUs, memory, disks, and last backup of every virtual machine, with its IP and MAC addresses and tags. |
| Snapshots | Source VM, date, age, size, and memory included for every snapshot. |
| Pools | Master host, host and VM counts, XCP-ng version, high availability. |
| Hosts | Missing patches, CPUs, memory, version, server model, serial number, boot time. |
| Networks | Pool, VM count, VLAN, and MTU for every network. Physical NICs and VM NICs have their own sheets. |
| Storage | Size, used space, type, and sharing for every SR. Disks, connections, and orphaned disks have their own sheets. |
| Unprotected VMs | VMs with no successful backup in the last 7 days, from Xen Orchestra's backup logs, with the reason. |
| Health | Automatic checks, each linking to the sheet with the details. |

### Health checks

- Snapshot older than 7 days.
- SR more than 80% full (warning) or 90% full (critical).
- VM with no successful backup in 7 days (critical, or warning if it's halted).
- Missing guest tools, missing patches, mounted ISOs, and HA disabled on a multi-host pool.

## Requirements

- Windows 10 or 11, or Windows Server 2019 or later, x64. No administrator rights needed.
- Xen Orchestra: the latest release or one of the two before it. MZT connects only to Xen Orchestra, never directly to your XCP-ng hosts.
- A read-only Xen Orchestra user and its access token. MZT sees the objects this user can access.
- HTTPS access (port 443) from your computer to Xen Orchestra. A self-signed certificate is accepted once you've checked its fingerprint.

## Download

Official builds are published on the [Merlin Zen Tools website](https://mzt.merlin-omnivision.com/en/download). Fill in the short form on the download page and the download link is sent to you by e-mail. Each release has two files:

| File | What it is |
| --- | --- |
| `MerlinZenTools.exe` | The desktop app. |
| `mzt.exe` | The command-line version. |

A macOS version is in the works.

### Verify your download

Every file is signed with Authenticode (publisher: Selceon), and its SHA-256 checksum is published on the download page. In PowerShell:

```powershell
# Compare with the SHA-256 shown on the download page: True means the file is intact.
(Get-FileHash .\MerlinZenTools.exe -Algorithm SHA256).Hash -eq '<SHA-256 from the download page>'

# Check the signature: Status must be Valid, and the signer Selceon.
Get-AuthenticodeSignature .\MerlinZenTools.exe | Format-List Status, SignerCertificate
```

## Command line

`mzt.exe` produces the same exports as the app (Excel, CSV, or JSON), so you can schedule inventories with Windows Task Scheduler.

## Privacy

- **Runs locally.** The inventory is built and saved on your computer.
- **No telemetry.** Your inventory leaves your computer only if you send it yourself.
- **Update check.** Once a day, MZT checks for a new version and sends only its own version number. You can turn this check off.

## Merlin Omnivision and the Audit option

MZT works on its own. With [Merlin Omnivision](https://www.merlin-omnivision.fr/), your exports feed the virtualized infrastructure audit and Migration Advisor, so you can track your environment over time.

From MZT, the Audit button sends your inventory to Merlin Omnivision, only if you choose to. An expert analyzes it and gives you a prioritized report: risks, backups, capacity, updates, recommendations. The Audit option is paid; MZT itself stays free.

## Report a bug or suggest a feature

Open an [issue](../../issues) in this repository.

To report a security vulnerability, don't open a public issue: follow the instructions in [security.txt](https://mzt.merlin-omnivision.com/.well-known/security.txt).

## License

Merlin Zen Tools is open source software, licensed under the [Apache License, Version 2.0](LICENSE).

Merlin Zen Tools is a Selceon product. XCP-ng, Xen Orchestra, and Vates are trademarks of Vates. Selceon is not affiliated with Vates. RVTools is a trademark of its owner; VMware and vSphere are trademarks of Broadcom. Merlin Zen Tools is not affiliated with or endorsed by them.
