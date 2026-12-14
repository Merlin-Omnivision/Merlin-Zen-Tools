<p align="center">
  <img src="assets/merlin-eye.png" width="96" height="96" alt="">
</p>

<h1 align="center">Merlin Zen Tools</h1>

<p align="center">
  A complete inventory of your XCP-ng infrastructure, in minutes
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="License: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20x64%20%7C%20macOS-0078D6" alt="Platform: Windows x64, macOS">
  <img src="https://img.shields.io/badge/Xen%20Orchestra-read--only-2e7d32" alt="Xen Orchestra: read-only">
</p>

<p align="center">
  English | <a href="README.fr.md">Français</a>
</p>

Merlin Zen Tools (MZT) connects read-only to Xen Orchestra and inventories the XCP-ng pools it manages: VMs, hosts, storage, networks, snapshots, and backups. The result is an Excel workbook of more than 30 sheets, ready to filter, sort, and share. You can also export to CSV or JSON, and draw the platform in an architecture diagram for draw.io.

If you know RVTools for VMware vSphere, MZT follows the same philosophy: a free Windows tool that exports a complete inventory of your infrastructure to Excel. MZT brings it to XCP-ng, through Xen Orchestra.

- Free and open source, under the Apache 2.0 license. No account, no time limit, businesses included.
- Runs on Windows 10 or 11 (x64) and on Apple silicon Macs with macOS 13 or later. Nothing to install, no administrator rights.
- Read-only: MZT never changes anything in Xen Orchestra or in your pools.

## How it works

[![MZT in 30 seconds](assets/mzt-30s.jpg)](https://mzt.merlin-omnivision.com/Merlin-ZEN-Tools-30s.mp4)

[Watch MZT in 30 seconds](https://mzt.merlin-omnivision.com/Merlin-ZEN-Tools-30s.mp4): from an inventory request to an Excel workbook.

1. **Connect Xen Orchestra.** Enter your Xen Orchestra address and an access token created in Xen Orchestra. The token is kept in the system’s secret store (Credential Manager on Windows, Keychain on Mac), never in a file.
2. **Run the inventory.** MZT queries the Xen Orchestra API read-only. Nothing is changed.
3. **Export.** To Excel, CSV, or JSON, from the app or the command line, with an architecture diagram for draw.io from the app. Anonymize the export before you share it (names, IP addresses, users…).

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

## Architecture diagram

From the app, the export can add a `.drawio` file that draws the platform as Xen Orchestra describes it, on A3 landscape pages. It opens in [draw.io](https://www.drawio.com/) (diagrams.net), online or installed.

![A host page of the draw.io diagram: network cards wired to the networks, shared storage, and one card per VM with its system, addresses, backup, and health problems](assets/mzt-drawio-host.png)

*A host page of the diagram, with fictitious data.*

- **Overview:** the Xen Orchestra server, the sites, each pool with its hosts, shared storage, N+1 capacity, and HA, then the backup repositories and proxies.
- **One page per pool:** the networks and their subnets, the hosts in their rack with their network cards wired to the networks, the shared storage, and the VMs of each host.
- **One page per host:** model, CPU, memory, license, GPUs, network cards, and the SRs it reaches, then one card per VM.
- **Backups:** what is backed up, the jobs with their schedules in plain words, their retention and last run, and the repositories they write to.

Layers can be hidden, a click goes from page to page, and hovering over a shape shows its details and health problems. Xen Orchestra tags `site:<name>` on pools and `rack:<name>` on hosts become frames.

## Requirements

- Windows 10 or 11, 64-bit (x64), or macOS 13 or later on an Apple silicon Mac (no version for Intel-based Macs). No administrator rights needed.
- Xen Orchestra 6.9 or later (xo-server 5.211.0 or later). MZT connects only to Xen Orchestra, never directly to your XCP-ng hosts.
- A Xen Orchestra access token. MZT sees the objects the token’s account can access: for a complete inventory, use an administrator account. MZT itself only reads; create a token just for MZT, with an expiration date.
- HTTPS access (port 443) from your computer to Xen Orchestra. A self-signed certificate is accepted once you've checked its fingerprint.

## Download

Official builds are published on the [Merlin Zen Tools website](https://mzt.merlin-omnivision.com/en/download). Fill in the short form on the download page and the download link is sent to you by e-mail. Each release has the desktop app and the command-line version:

| File | What it is |
| --- | --- |
| `MerlinZenTools.exe` | The desktop app for Windows. |
| `mzt.exe` | The command-line version for Windows. |
| `Merlin Zen Tools.app` | The desktop app for Mac. |
| `mzt` | The command-line version for Mac. |

The Mac app isn’t notarized by Apple: the first time you open it, allow it in System Settings, Privacy & Security, with the “Open Anyway” button.

The [user guide](https://mzt.merlin-omnivision.com/guides/mzt-user-guide.pdf) (PDF) covers installation, connecting to Xen Orchestra, exports, the Audit option, the command line, and troubleshooting.

### Verify your download

Every file’s SHA-256 checksum is published on the download page, and Windows files are signed with Authenticode (publisher: Selceon). In PowerShell:

```powershell
# Compare with the SHA-256 shown on the download page: True means the file is intact.
(Get-FileHash .\MerlinZenTools.exe -Algorithm SHA256).Hash -eq '<SHA-256 from the download page>'

# Check the signature: Status must be Valid, and the signer Selceon.
Get-AuthenticodeSignature .\MerlinZenTools.exe | Format-List Status, SignerCertificate
```

On a Mac, compare the output of `shasum -a 256` with the checksum on the download page.

## Command line

`mzt` (`mzt.exe` on Windows) runs the same collection as the app and exports to Excel, CSV, or JSON, without a window, so you can schedule inventories, for example with Windows Task Scheduler. It can also prepare and send audits.

## Privacy

- **Runs locally.** The inventory is built and saved on your computer.
- **No telemetry.** MZT talks only to your Xen Orchestra: no usage statistics, no account, no update check.
- **Audit, only if you start one.** MZT sends Merlin Omnivision an anonymized package, only when you click Send. The table that restores the real names never leaves your computer.

## Merlin Omnivision and the Audit option

MZT works on its own. With [Merlin Omnivision](https://www.merlin-omnivision.fr/), your exports feed the virtualized infrastructure audit and Migration Advisor, so you can track your environment over time.

With a license key from Merlin Omnivision, MZT prepares an anonymized package of your inventory and sends it, only when you click Send; without Internet access, you upload the package yourself on the Merlin Omnivision website. The report comes back into MZT, which puts your real names back in. It covers the state of the platform, best practices, security posture, the latest information from Vates for your versions, and recommendations. The Audit option is paid; MZT itself stays free.

## Report a bug or suggest a feature

[Open an issue](../../issues/new/choose) with the **Bug** or **Suggestion** form. Check the [existing issues](../../issues) first: yours may already be there.

Issues are public: don't include your Xen Orchestra address, server or VM names, IP addresses, tokens, or license keys. To share data, use MZT's anonymized export. No GitHub account? Write to contact@selceon.com.

To report a security vulnerability, don't open a public issue: see [SECURITY.md](SECURITY.md).

## License

Merlin Zen Tools is open source software, licensed under the [Apache License, Version 2.0](LICENSE).

Merlin Zen Tools is a Selceon product. XCP-ng, Xen Orchestra, and Vates are trademarks of Vates. Selceon is not affiliated with Vates. RVTools is a trademark of its owner; VMware and vSphere are trademarks of Broadcom. Merlin Zen Tools is not affiliated with or endorsed by them.
