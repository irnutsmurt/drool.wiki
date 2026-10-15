**[DROOL User Guide](Home)**

<!-- docs-version: see the note at the top of Home.md. -->
*For the development version (`main`); no stable release yet.*

**[Troubleshooting](Troubleshooting)** · **[Glossary](Glossary)**

<details open>
<summary><b>Getting started</b></summary>

- [What DROOL Does](What-DROOL-Does)
- [Installing DROOL](Installing-DROOL)
  - [Docker Compose](Install-With-Docker-Compose)
  - [Synology NAS](Install-On-a-Synology-NAS)
  - [Compose Data Volume](Compose-Data-Volume)
  - [Podman](Install-With-Podman)
  - [Package (.deb, .rpm)](Install-From-a-Package)
  - [Release Archive](Install-From-the-Release-Archive)
- [First Login](First-Login)
- [Your First Host](Your-First-Host)
- [SSH vs Shepherds](SSH-vs-Shepherds)
- [Secure Your Installation](Secure-Your-Installation)
- [Updating DROOL](Updating-DROOL)
- [About the Examples](About-the-Examples)

</details>

<details>
<summary><b>Managing hosts</b></summary>

- [Adding a Host](Adding-a-Host)
- [DROOL's Own SSH Account](Dedicated-SSH-Account)
- [SSH Credentials](SSH-Credentials)
- [SSH Host Key Verification](SSH-Host-Key-Verification)
- [Testing a Connection](Testing-a-Connection)
- [Host Details](Host-Details)
- [Packs](Packs)
- [Tags](Tags)
- [Jump Hosts](Jump-Hosts)
- [Installing a Shepherd](Installing-a-Shepherd)
- [Shepherd Capability Presets](Shepherd-Capability-Presets)
- [SSH Fallback](SSH-Fallback)
- [Updating Shepherds](Updating-Shepherds)
- [Removing a Host](Removing-a-Host)

</details>

<details>
<summary><b>Monitoring</b></summary>

- [Fleet Monitoring](Fleet-Monitoring)
- [Host Monitoring](Host-Monitoring)
- [CPU, Memory and Load](CPU-Memory-and-Load)
- [Filesystems and Disk Space](Filesystems-and-Disk-Space)
- [Storage Health](Storage-Health)
- [Temperatures](Temperatures)
- [GPUs](GPUs)
- [Service Monitoring](Service-Monitoring)
- [Monitoring Settings](Monitoring-Settings)
- [Health Overrides](Health-Overrides)
- [SSH vs Shepherd Monitoring](Monitoring-Through-SSH-vs-Shepherd)
- [What "Unknown" Means](What-Unknown-Means)

</details>

<details>
<summary><b>Alerts</b></summary>

- [Understanding Alerts](Understanding-Alerts)
- [Acknowledging an Alert](Acknowledging-an-Alert)
- [Maintenance Mode](Maintenance-Mode)
- [Email Notifications](Email-Notifications)
- [Discord Notifications](Discord-Notifications)
- [Slack Notifications](Slack-Notifications)
- [Telegram Notifications](Telegram-Notifications)
- [Webhooks](Webhooks)
- [Notification Routing](Notification-Routing)
- [Recovered vs Cleared](Recovered-vs-Cleared-by-Configuration)

</details>

<details>
<summary><b>Running work</b></summary>

- [Running a Command](Running-a-Command)
- [Running a Script](Running-a-Script)
- [Installing Packages](Installing-Packages)
- [Removing Packages](Removing-Packages)
- [Updating Packages](Updating-Packages)
- [System Updates](System-Updates)
- [Rebooting Hosts](Rebooting-Hosts)
- [Managing Services](Managing-Services)
- [Understanding Run Results](Understanding-Run-Results)
- [Failed, Interrupted and Unknown](Failed-Interrupted-and-Unknown-Outcomes)

</details>

<details>
<summary><b>Files</b></summary>

- [Browsing Files](Browsing-Files)
- [Uploading and Downloading](Uploading-and-Downloading)
- [Editing Files](Editing-Files)
- [Administrator Privileges](Administrator-Privileges)
- [Permissions and Ownership](Permissions-and-Ownership)
- [Deploying a File to Many Hosts](Deploying-a-File-to-Multiple-Hosts)
- [Validation Before Deployment](Validation-Before-Deployment)
- [Reloading or Restarting a Service](Reloading-or-Restarting-a-Service)
- [Rolling Back a File](Rolling-Back-a-File)

</details>

<details>
<summary><b>Automation</b></summary>

- [Schedules](Schedules)
- [Workflows](Workflows)
- [Canary Hosts](Canary-Hosts)
- [Batches and Failure Thresholds](Batches-and-Failure-Thresholds)
- [Maintenance Windows](Maintenance-Windows)
- [Missed Runs](Missed-Runs)
- [Workflow Revisions](Workflow-Revisions)

</details>

<details>
<summary><b>Desired State</b></summary>

- [What Desired State Is](What-Desired-State-Is)
- [Creating a Baseline](Creating-a-Baseline)
- [Applying a Baseline](Applying-a-Baseline)
- [Drift](Drift)
- [Conflicts](Conflicts)
- [Review Difference](Review-Difference)
- [Accept Current State](Accept-Current-State)
- [Restore Managed State](Restore-Managed-State)
- [Automatic Restore](Automatic-Restore)

</details>

<details>
<summary><b>Firewall</b></summary>

- [What DROOL's Firewall Does](What-DROOLs-Firewall-Does)
- [Before Enabling Enforcement](Before-Enabling-Enforcement)
- [Firewall Modes](Firewall-Modes)
- [Firewall Policy](Firewall-Policy)
- [Topology View](Topology-View)
- [Rules View](Rules-View)
- [YAML View](YAML-View)
- [Networks and CIDRs](Networks-and-CIDRs)
- [Services and Ports](Services-and-Ports)
- [Packs in Firewall Rules](Packs-in-Firewall-Rules)
- [Applying the Policy](Applying-the-Firewall-Policy)
- [Management Path Protection](Management-Path-Protection)
- [Automatic Rollback Protection](Automatic-Rollback-Protection)
- [Can A Reach B?](Can-A-Reach-B)
- [Firewall Drift](Firewall-Drift)
- [Emergency Override](Emergency-Override)
- [Recovering From a Problem](Recovering-From-a-Firewall-Problem)

</details>

<details>
<summary><b>Network Activity</b></summary>

- [What DROOL Can See](What-DROOL-Can-See)
- [Shepherd vs SSH Visibility](Agent-vs-SSH-Visibility)
- [Connection Details](Connection-Details)
- [Internal vs External](Internal-vs-External)
- [GeoIP and ASN](GeoIP-and-ASN)
- [Classifying Traffic](Classifying-Traffic)
- [Policy Classification](Policy-Classification)
- [Policy From Observed Traffic](Creating-a-Policy-From-Observed-Traffic)

</details>

<details>
<summary><b>Security</b></summary>

- [Two-Factor Authentication](Two-Factor-Authentication)
- [Re-authentication](Re-authentication)
- [Users and Roles](Users-and-Roles)
- [API Tokens](API-Tokens)
- [Short-Lived SSH Certificates](Short-Lived-SSH-Certificates)
- [Moving Hosts to SSH Certificates](Moving-Hosts-to-SSH-Certificates)
- [SSH CA Rotation](SSH-CA-Rotation)
- [Shepherd PKI](Shepherd-PKI)
- [Agent Root CA Offline](Taking-the-Agent-Root-CA-Offline)
- [Audit Log](Audit-Log)
- [Remote Audit Copy](Remote-Audit-Copy)
- [The Master Key](Master-Key)
- [Key Rotation](Key-Rotation)

</details>

<details>
<summary><b>Backup and recovery</b></summary>

- [Backup and Recovery](Backup-and-Recovery)
- [What a Backup Contains](What-a-Backup-Contains)
- [What It Doesn't Contain](What-a-Backup-Does-Not-Contain)
- [Docker Backup](Docker-Backup)
- [Native Installation Backup](Native-Installation-Backup)
- [Podman Backup](Podman-Backup)
- [Verifying a Backup](Verifying-a-Backup)
- [Restoring a Controller](Restoring-a-Controller)
- [What Happens After Restore](What-Happens-After-Restore)
- [Host Reconciliation](Host-Reconciliation)
- [Recovering Without Credentials](Recovering-Without-Credentials)

</details>

<details>
<summary><b>Troubleshooting</b></summary>

- [Troubleshooting (start here)](Troubleshooting)
- [Setup Problems](Setup-Problems)
- [Host Won't Connect](Host-Wont-Connect)
- [SSH Host Key Changed](SSH-Host-Key-Changed)
- [Authentication Failed](Authentication-Failed)
- [Sudo Failed](Sudo-Failed)
- [Shepherd Offline](Shepherd-Offline)
- [Shepherd Incompatible](Shepherd-Incompatible)
- [Package Manager Busy](Package-Manager-Busy)
- [dpkg Was Interrupted](dpkg-Was-Interrupted)
- [Service Won't Start](Service-Wont-Start)
- [Firewall Apply Rolled Back](Firewall-Apply-Rolled-Back)
- [Host Shows Unknown](Host-Shows-Unknown)
- [Monitoring Is Stale](Monitoring-Is-Stale)
- [Notification Failed](Notification-Failed)
- [Run Outcome Unknown](Run-Outcome-Unknown)
- [Restore Needs Attention](Restore-Needs-Attention)

</details>

<details>
<summary><b>Reference</b></summary>

- [Glossary](Glossary)
- [Supported Platforms](Supported-Platforms)
- [Status Meanings](Status-Meanings)
- [Ports and Files](Ports-and-Files)
- [Configuration](Configuration)
- [Command Line](Command-Line)
- [Webhook Reference](Webhook-Reference)
- [Remote Audit Copy Reference](Remote-Audit-Copy-Reference)

</details>
