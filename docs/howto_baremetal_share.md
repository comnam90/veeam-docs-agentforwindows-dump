---
title: "Restoring from Shared Folder"
product: "agentforwindows"
doc_type: "userguide"
source_url: "https://helpcenter.veeam.com/docs/agentforwindows/userguide/howto_baremetal_share.html"
last_updated: "2026"
product_version: "13.1.0.544"
---

# Restoring from Shared Folder


To perform bare metal recovery from a backup stored in a network shared folder, do the following:

1. Power on your computer. Make sure that the USB drive is set as the primary boot source.

![Restoring from Shared Folder](images/howto_efi.webp "Set USB Drive as Primary Boot Source")

1. Insert the bootable USB drive with the Veeam Recovery Media into a USB slot on the computer.
2. Restart the computer. Veeam Agent for Microsoft Windows will load the Microsoft Windows RE from the Veeam Recovery Media.
3. In the Veeam Recovery Media view, click the Network Settings button and select a network over which you want to connect to the shared folder with the backup file. Click OK.

![Restoring from Shared Folder](images/ep_baremetal_network_settings.webp "Select Network")

1. In the Veeam Recovery Media view, click Bare Metal Recovery.

[![Start Bare Metal Recovery](images/ep_bare_metal_recovery.webp)](images/ep_bare_metal_recovery.webp "Start Bare Metal Recovery")

1. At the Backup Location step of the wizard, select Network storage. Click Next.

![Restoring from Shared Folder](images/howto_bare_backup.webp "Specify Backup Location")

1. At the Network Storage step of the wizard, select Shared folder. Click Next.

![Restoring from Shared Folder](images/ep_baremetal_folder.webp "Specify Network Storage Type")

1. At the Shared Folder step of the wizard, specify settings of the shared folder where the backup is located. Click Next.

![Restoring from Shared Folder](images/ep_baremetal_share.webp "Specify Shared Folder UNC Path and Credentials")

1. At the Backup step of the wizard, select the necessary backup in the shared folder. Click Next.

![Restoring from Shared Folder](images/ep_baremetal_backup.webp "Select Backup to Restore from")

1. At the Restore Point step of the wizard, select a restore point from which you want to restore data. Click Next.

![Restoring from Shared Folder](images/ep_baremetal_point.webp "Select Restore Point")

1. At the Restore Mode step of the wizard, select Entire computer.

![Restoring from Shared Folder](images/howto_bare_mode.webp "Specify Restore Mode")

1. Click Next, then click Restore to start the data recovery process.
2. Once restore is completed, click Finish to close the wizard.
3. Reboot the computer.

Page updated 2026-08-04

