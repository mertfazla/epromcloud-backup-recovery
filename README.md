# E-Cloud | Windows Backup and Recovery

[Türkçe](README.tr.md) · **English**

E-Cloud protects Windows servers, workstations and business data. The Windows agent captures backups, the on-premises E-Cloud Server manages local and NAS storage, and a separately scheduled off-site copy provides another recovery path.

[Screenshot gallery](screenshots.md) · [Architecture and technical case study](technical-case-study.md) · [Product website](https://www.epromcloud.com/)

## From backup configuration to transfer status

The example follows three SQL databases and three watched folders in the E-Cloud Agent.

### 1. Schedule SQL Server backups

- **Per-database schedule** · The ERP, warehouse and production databases have separate run times and retention limits. An operator can also run a job manually.
- **Backup output** · The reviewed agent writes a dated `.bak` file to the configured destination and checks whether the file was created and has content.
- **Operator view** · The table shows the destination, run times, retention count and last backup time together.

![SQL Server backup schedules, retention and last backups in E-Cloud Agent](assets/en/agent-sql-schedules.png)

- **Example** · The warehouse database is scheduled for 03:15 with 14 retained backups. The ERP and production databases have different schedules.

### 2. Browse backed-up files and choose a version

- **Folder retention** · The operator chooses which files or folders to monitor and how many versions to keep. The example retains 7 for finance, 14 for warehouse operations and 5 for technical documents.
- **File explorer** · In the agent’s shared files view, open a backed-up folder, navigate to a subfolder and search by file name. Expanding a file shows the available versions, upload dates and a download action for each.

![E-Cloud Agent file explorer with three dated versions of the monthly close workbook](assets/en/agent-file-explorer.png)

- **Example** · Finance → Closing shows three copies of the same workbook. The operator can choose the date they need before requesting a download.

### 3. Follow the queue after a backup is created

- **Separate transfer queue** · File changes that qualify for upload enter a SQLite-backed queue. This gives the agent a persistent record of pending work and retry state.
- **Progress and failures** · The dashboard shows storage use alongside queued uploads, transfer progress and failures. This helps an operator distinguish a backup created on the machine from a copy still being transferred.

![Storage dashboard and transfer status showing 18 of 26 chunks uploaded](assets/en/agent-transfer-queue.png)

- **Verified locally** · The agent rendered three backup schedules, per-folder retention, and a sample queue with one pending, one in progress and one failed. The active transfer showed **18 of 26 chunks**. [Validation details](technical-case-study.md#local-validation)

## Product capabilities

### Windows and database protection

- **Windows disk images** · The Windows service captures an initial VHDX image and uses changed-block tracking on subsequent jobs. VSS supports capture of active volumes and locked files.
- **File and folder versions** · Configurable version limits preserve earlier copies. Local staging can hold versions during a connectivity interruption.
- **SQL Server and PostgreSQL** · The current product documents separate database plans, verification, staging checks, automatic retry, and count-based or tiered retention. [Database backup](https://www.epromcloud.com/veritabani-yedekleme)

### Storage and off-site copies

- **On-premises server and NAS** · E-Cloud Server receives backups and writes to server disks or configured NAS targets. The documented deployment keeps NAS write access on the server.
- **Readable NAS copies** · Selected file and database exports can be kept as directly usable files under NAS access controls.
- **Encrypted cloud copy** · The product documents encrypted chunks and metadata, deduplication, resume after interruptions, and a separate cloud schedule and retention policy. [Storage and deployment](https://www.epromcloud.com/nasil-calisir) · [Cloud backup](https://www.epromcloud.com/bulut-yedekleme)

### Fleet management and recovery

- **Enroll devices and apply plans** · Use server discovery and an IT PIN, then assign defaults, group plans and device exceptions.
- **Monitor jobs and capacity** · Review overdue and failed jobs, capacity trends, CSV exports and scheduled report emails. The portal covers licenses, devices and cloud copies.
- **Recover the right version** · Choose a device and dated point, browse and restore files or folders, and verify recovered files with SHA-256. The documented options also include mounting a VHDX and retrieving cloud copies when the on-premises server is unavailable. [Central management](https://www.epromcloud.com/merkezi-yedekleme-yonetimi) · [Restore and recovery](https://www.epromcloud.com/yedekten-geri-yukleme)
