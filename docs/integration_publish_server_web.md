---
title: "Step 5. Select Target Server"
product: "agentforwindows"
doc_type: "userguide"
source_url: "https://helpcenter.veeam.com/docs/agentforwindows/userguide/integration_publish_server_web.html"
last_updated: "2026"
product_version: "13.1.0.544"
---

# Step 5. Select Target Server


At the Target step of the wizard, from the Target server drop-down list, select a server that will have access to the disk content. You can select the following servers depending on the OS of the Veeam Agent computer:

* Linux server — for Linux-based Veeam Agent computers.
* Microsoft Windows server — for Microsoft Windows-based Veeam Agent computers.

You can select one of the following types of servers:

* A server added to the backup infrastructure.

If you want to add a new server to the backup infrastructure at this step, click Add New. In this case, you will be able to add a new Microsoft Windows server or a new Linux server. To learn more, see the [Adding Microsoft Windows Servers](https://helpcenter.veeam.com/docs/vbr/userguide/add_windows_server.html?ver=13) and [Adding Linux Servers](https://helpcenter.veeam.com/docs/vbr/userguide/add_linux_server.html?ver=13) sections in the Veeam Backup & Replication User Guide.

* A temporary server. In this case, from the Target server drop-down list, select Specify a different host. In the Target Server window, specify the following settings:

1. In the Host name field, specify a server name or IP address of the server.
2. Select the account from the Credentials list. If you have not set up credentials beforehand, click the Manage accounts link or click Add on the right to add a new account in the Credentials Manager. To learn more, see the [Credentials Manager](https://helpcenter.veeam.com/docs/vbr/userguide/credentials_manager.html?ver=13) section in the Veeam Backup & Replication User Guide.

If prompted, specify credentials for the target server.

Page updated 2026-07-29

