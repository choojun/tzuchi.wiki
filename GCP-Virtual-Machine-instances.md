# Create and connect to a Virtual Machine (VM) in GCP

1. In the subscribed GCP console, Click **Navigation menu** > **VM Instances**. 

![](https://cdn.qwiklabs.com/ys6iMIcCdqxJbju9lFReGKUgYd1vCk2WNo8zOm4ZJjA%3D)

2. On the **VM Instances** page, click **Create**.

3. On the **Create an instance** page, for **Name** type **dev-instance** (locate a useful name), and select the **us-central1-f** (preferable server location) zone.

4. In the **Identity and API access**, **Access Scopes** section, select **Allow full access to all Cloud APIs**.

5. In the **Firewall** section, enable **Allow HTTP traffic**.

6. Leave the remaining settings as their defaults (or change to other Operating System, e.g. Microsoft Windows Server 2019, under the option in **Boot disk**), and click **Create**. It takes a moment for the VM to be provisioned and started.

![](https://cdn.qwiklabs.com/wZ5deJiFc8KEU4%2FGSpJA43m693RgtMzCNIpxLusvS%2BA%3D)

7. On the **VM instances** page, in the row for the **dev-instance**, click **SSH** (in the **Connect** column - for Unix/Linux only). This launches a browser-hosted SSH session. If you have a popup blocker, you may need to click twice. There's no need to configure or manage SSH keys.

![](https://cdn.qwiklabs.com/csDciZU%2Fm0KVLBH%2FcV7lZrHQy7qAHyHKy%2BxqiWniVZY%3D)

Read more on bring up **Windows Server**, **SQL Server**, deploying **Active Directory** and **IIS web server** in GCP at URL https://cloud.google.com/compute/docs/instances/windows/
