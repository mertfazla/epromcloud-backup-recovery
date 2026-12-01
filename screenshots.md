# E-Cloud Agent screens

[Türkçe](screenshots.tr.md) · **English**

[Project overview](README.md) · [Technical case study](technical-case-study.md)

All four views were captured from the running E-Cloud Agent 1.2.4 React interface. Demo Electron responses supplied the database names, folders, times and transfer state. The English labels were translated in the local capture, using the same scenario and framing as the Turkish gallery.

## SQL Server schedules

- **Per-database plans** · ERP, warehouse and production jobs have separate run times, retention limits and last backup timestamps.

![SQL Server backup schedules and retention in English](assets/en/agent-sql-schedules.png)

## File explorer and dated versions

- **Folder navigation** · The agent’s shared files view shows subfolders and supports search by file name. The sample follows **Finance → Closing**.
- **Choose a version** · The expanded workbook lists three dated copies, each with its own download action.

![E-Cloud Agent file explorer and a workbook's dated versions in English](assets/en/agent-file-explorer.png)

## Storage overview

- **Capacity** · The fictional account uses 112.4 GB out of a 300 GB quota. The dashboard also shows the three watched folders and received file categories.

![Agent storage and file categories in English](assets/en/agent-overview.png)

## Transfer queue

- **Transfer status** · One item is queued, one is in progress and one has failed. The active item shows 18 of 26 chunks complete.

![Agent dashboard showing upload progress and failures in English](assets/en/agent-transfer-queue.png)

The on-premises management console, cloud portal and restore wizard are described from product documentation. [Technical case study](technical-case-study.md)
