# E-Cloud technical case study

[Türkçe](technical-case-study.tr.md) · **English**

[Project overview](README.md) · [Application screens](screenshots.md)

## The operating problem

A Windows estate may run ERP and inventory databases on servers, manage shared office files and serve multiple branches with differing connectivity. IT needs to know which computers are protected, whether their last scheduled copy arrived and what can be recovered after an accidental overwrite, a failed server or a ransomware incident. Backup layers are designed around those recovery paths.

## Documented product architecture

```mermaid
flowchart LR
    agent["Windows agent<br/>Disk images, file versions, database backups"]
    server["On-premises E-Cloud Server<br/>Policy, backup ingestion and web console"]
    local["Server disk<br/>Local recovery"]
    nas["NAS shares<br/>Repository and readable copies"]
    cloud["E-Cloud off-site storage<br/>Encrypted copy"]
    portal["Management portal<br/>Fleet, licensing and cloud downloads"]

    agent --> server
    server --> local
    server --> nas
    server -->|"Independent cloud schedule"| cloud
    cloud --> portal
```

- **Capture on the machine.** A Windows service runs without a user session. The first image is a full VHDX. Subsequent images track changed blocks using NTFS information. VSS provides a snapshot of active volumes and helps read locked files. The product also describes resumable image transfer and local staging for versions while the server is unreachable. [Server and PC backup](https://www.epromcloud.com/sunucu-yedekleme) · [Feature reference](https://www.epromcloud.com/ozellikler)
- **Apply database-specific policies.** The current product documents SQL Server `COPY_ONLY` with checksums and optional `RESTORE VERIFYONLY`, and PostgreSQL custom-format dumps with `pg_restore` read-through verification. Schedules and retention apply per database. It also documents staging-space checks, retry, tiered retention and optional restore drills to a separate database. [Database backup](https://www.epromcloud.com/veritabani-yedekleme)
- **Write from the server.** The on-premises E-Cloud Server collects backups, verifies incoming chunk identities, deduplicates content and writes to server disks and configured NAS shares. Endpoint agents connect to the server. NAS credentials stay with the server. The product also supports directly readable file and database copies on NAS, which rely on NAS access controls. [Deployment and data flow](https://www.epromcloud.com/nasil-calisir) · [NAS and local storage](https://www.epromcloud.com/nas-yedekleme)
- **Keep an independent off-site copy.** The vendor describes AES-256-GCM encryption of stored chunks, Windows DPAPI for server-side key protection, and encrypted file metadata for cloud copies. Cloud scheduling and retention can differ from local policy. Transfer can resume after a connectivity interruption. This supports a 3-2-1 deployment across source data, a local or NAS copy and an off-site copy. [Encrypted cloud backup](https://www.epromcloud.com/bulut-yedekleme) · [Feature reference](https://www.epromcloud.com/ozellikler) · [3-2-1 guide](https://www.epromcloud.com/blog/3-2-1-yedekleme-kurali-nedir)
- **Manage a fleet.** Policies flow from defaults to groups to devices, with device-specific exceptions. Agent setup includes server discovery and IT PIN enrollment. The product documents alerts for failed and overdue work, capacity projections, CSV and scheduled report email. The portal covers licenses, devices and cloud backup visibility across servers. [Central management](https://www.epromcloud.com/merkezi-yedekleme-yonetimi) · [SMB deployment](https://www.epromcloud.com/kobi-yedekleme) · [Multi-site example](https://www.epromcloud.com/blog/cok-subeli-firmalarda-yedekleme)
- **Recover at the appropriate granularity.** Select a device and dated backup point, browse the contents and restore a file or folder. Verify file integrity with SHA-256 and record the recovery reason. The product also documents mounting a VHDX and retrieving files from the cloud portal if the on-premises server is unavailable. Repository access controls, version history and off-site copies support recovery from ransomware. [Recovery](https://www.epromcloud.com/yedekten-geri-yukleme) · [Ransomware recovery](https://www.epromcloud.com/fidye-yazilimi-korumasi)

## Example recovery walkthrough

Suppose a manufacturer’s finance team overwrites a month-end workbook. IT uses the machine and last known good time to choose a backup point, browses to the file and validates the recovered copy before returning it to the team. If the affected server is unavailable, the documented cloud path gives an administrator another copy. This is an illustrative product workflow. The gallery demonstrates the reviewed agent’s scheduling, file-retention and transfer UI with synthetic records.

## Implementation examined locally

The reviewed desktop snapshot and web server expose a specific slice of the system:

| Layer | Observed implementation |
| --- | --- |
| Windows desktop | Electron main process, an IPC preload bridge and a React renderer. Background operations are exposed to the UI through named methods and events. |
| SQL Server workflow | Scheduled or manual runs, SQL Server connectivity and database selection, timestamped `.bak` files, recorded run status and local count-based cleanup. |
| File workflow | Chokidar observes configured paths and applies a file stability window before handling changes. File versions are managed with a retained-count policy. A SQLite table persists upload work and retry state. |
| Transfer and feedback | A queue processor and retry service drive chunked transfers. The agent subscribes to queue totals and per-transfer progress through the preload bridge. |
| Web console | Next.js and React pages for file browsing and storage visibility. The local backend contains upload/download endpoints, job logging, and TrueNAS integration for dataset and storage information. |

**Why separate backup creation and transfer?** The SQL scheduler can create a local backup while the network is unavailable. For configured watched paths, file detection and transfer are handled by a separate queue. This gives the UI distinct states for a backup artifact and the progress of getting a copy off the machine.

**File explorer in the agent.** The Shared Files view filters recorded paths by the active folder and derives immediate subfolders from those paths. It groups entries for the same file into a list of dated versions. Selecting a download sends the chosen version to the Electron bridge. In the local fixture, folder navigation, search and the handoff for the selected version were exercised.

## Local validation

The gallery verifies rendering and navigation against sample Electron responses. English labels were translated for the local capture. The review traced desktop and web code and Git history. Live SQL backups, NAS or cloud transfers, and restores are outside the scope of this local run. The current VHDX, PostgreSQL, on-premises fleet console and restore implementation are described from published product documentation. The inspected desktop snapshot uses a different SQL backup command and its artifact check confirms file presence. The current product’s checksum and restore-verification options come from the vendor documentation.

[Product homepage](https://www.epromcloud.com/) · [Official Eprom Yazılım product overview](https://www.epromyazilim.com/yazilimlarimiz/e-cloud) · [Product blog](https://www.epromcloud.com/blog)
