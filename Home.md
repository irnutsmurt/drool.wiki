# DROOL User Guide

**DROOL** looks after a handful to a few dozen Linux machines from one web page: your homelab, a small
office, a club's servers. You install it once, open it in a browser, and from there you can see how
every machine is doing and change things on them, safely and with a record of who did what.

![DROOL's Overview for the example network: 6 hosts, 6 open alerts, 2 hosts drifted from their Desired State, the firewall in sync; what needs attention, the latest alerts and runs, updates, security advice and recent events](images/overview-fleet.png)

## What it can do

- **See every machine's health**: CPU, memory, disks and their health, temperatures, GPUs, services,
  with history and plain-English problems ([Fleet Monitoring](Fleet-Monitoring)).
- **Tell you when something's wrong**, by email, Discord, Slack or webhook, and when it's fixed
  ([Understanding Alerts](Understanding-Alerts)).
- **Run work on many machines at once**: commands, scripts, packages, updates, reboots, services, with
  each machine's output and careful rollouts ([Running a Command](Running-a-Command)).
- **Manage files**: browse, edit, upload, and deploy a file to many machines with validation and
  rollback ([Browsing Files](Browsing-Files)).
- **Automate**: schedules, reusable workflows, maintenance windows ([Schedules](Schedules)).
- **Keep machines the way they should be**: services, packages and files, with drift detection and safe
  restore ([What Desired State Is](What-Desired-State-Is)).
- **Manage firewalls from intent** ("web-servers may reach database-01 on PostgreSQL"), applied so that
  a mistake can't lock you out ([What DROOL's Firewall Does](What-DROOLs-Firewall-Does)).
- **See network activity**: what talks to what, and what your firewall says about it
  ([What DROOL Can See](What-DROOL-Can-See)).

More: [What DROOL Does](What-DROOL-Does).

## New here? Start with these

1. [Installing DROOL](Installing-DROOL): today the quickest way is
   [Docker Compose](Install-With-Docker-Compose), step by step from nothing installed
2. [First Login](First-Login)
3. [Your First Host](Your-First-Host)
4. [Secure Your Installation](Secure-Your-Installation)
5. [Backup and Recovery](Backup-and-Recovery): set up backups before you rely on DROOL

All examples follow one small, made-up network (`drool.example.net`, `web-01`, `media-01`, …): see
[About the Examples](About-the-Examples).

## Something isn't working?

Go to [Troubleshooting](Troubleshooting): find what you're seeing, and follow the link. The most
common ones:

- Installing, the setup code, or the first visit: [Setup Problems](Setup-Problems)
- A host is unreachable: [Host Won't Connect](Host-Wont-Connect)
- *Host key changed*: [SSH Host Key Changed](SSH-Host-Key-Changed)
- A run says *outcome unknown*: [Run Outcome Unknown](Run-Outcome-Unknown) (it does **not** mean
  failed)
- Anything says *Unknown*: [What "Unknown" Means](What-Unknown-Means)
- A firewall change was rolled back: [Firewall Apply Rolled Back](Firewall-Apply-Rolled-Back)

## The guide

| Section | Pages |
|---|---|
| **Getting started** | [What DROOL Does](What-DROOL-Does) · [Installing DROOL](Installing-DROOL) ([Docker Compose](Install-With-Docker-Compose) · [Podman](Install-With-Podman) · [Package](Install-From-a-Package) · [Release Archive](Install-From-the-Release-Archive)) · [First Login](First-Login) · [Your First Host](Your-First-Host) · [SSH vs Shepherds](SSH-vs-Shepherds) · [Secure Your Installation](Secure-Your-Installation) · [Updating DROOL](Updating-DROOL) · [About the Examples](About-the-Examples) |
| **Managing hosts** | [Adding a Host](Adding-a-Host) · [SSH Credentials](SSH-Credentials) · [SSH Host Key Verification](SSH-Host-Key-Verification) · [Testing a Connection](Testing-a-Connection) · [Host Details](Host-Details) · [Packs](Packs) · [Tags](Tags) · [Jump Hosts](Jump-Hosts) · [Installing a Shepherd](Installing-a-Shepherd) · [Shepherd Capability Presets](Shepherd-Capability-Presets) · [SSH Fallback](SSH-Fallback) · [Updating Shepherds](Updating-Shepherds) · [Removing a Host](Removing-a-Host) |
| **Monitoring** | [Fleet Monitoring](Fleet-Monitoring) · [Host Monitoring](Host-Monitoring) · [CPU, Memory and Load](CPU-Memory-and-Load) · [Filesystems and Disk Space](Filesystems-and-Disk-Space) · [Storage Health](Storage-Health) · [Temperatures](Temperatures) · [GPUs](GPUs) · [Service Monitoring](Service-Monitoring) · [Monitoring Settings](Monitoring-Settings) · [Health Overrides](Health-Overrides) · [SSH vs Shepherd Monitoring](Monitoring-Through-SSH-vs-Shepherd) · [What "Unknown" Means](What-Unknown-Means) |
| **Alerts** | [Understanding Alerts](Understanding-Alerts) · [Acknowledging an Alert](Acknowledging-an-Alert) · [Maintenance Mode](Maintenance-Mode) · [Email](Email-Notifications) · [Discord](Discord-Notifications) · [Slack](Slack-Notifications) · [Webhooks](Webhooks) · [Notification Routing](Notification-Routing) · [Recovered vs Cleared by Configuration](Recovered-vs-Cleared-by-Configuration) |
| **Running work** | [Running a Command](Running-a-Command) · [Running a Script](Running-a-Script) · [Installing Packages](Installing-Packages) · [Removing Packages](Removing-Packages) · [Updating Packages](Updating-Packages) · [System Updates](System-Updates) · [Rebooting Hosts](Rebooting-Hosts) · [Managing Services](Managing-Services) · [Understanding Run Results](Understanding-Run-Results) · [Failed, Interrupted and Unknown Outcomes](Failed-Interrupted-and-Unknown-Outcomes) |
| **Files** | [Browsing Files](Browsing-Files) · [Uploading and Downloading](Uploading-and-Downloading) · [Editing Files](Editing-Files) · [Administrator Privileges](Administrator-Privileges) · [Permissions and Ownership](Permissions-and-Ownership) · [Deploying a File to Multiple Hosts](Deploying-a-File-to-Multiple-Hosts) · [Validation Before Deployment](Validation-Before-Deployment) · [Reloading or Restarting a Service](Reloading-or-Restarting-a-Service) · [Rolling Back a File](Rolling-Back-a-File) |
| **Automation** | [Schedules](Schedules) · [Workflows](Workflows) · [Canary Hosts](Canary-Hosts) · [Batches and Failure Thresholds](Batches-and-Failure-Thresholds) · [Maintenance Windows](Maintenance-Windows) · [Missed Runs](Missed-Runs) · [Workflow Revisions](Workflow-Revisions) |
| **Desired State** | [What Desired State Is](What-Desired-State-Is) · [Creating a Baseline](Creating-a-Baseline) · [Applying a Baseline](Applying-a-Baseline) · [Drift](Drift) · [Conflicts](Conflicts) · [Review Difference](Review-Difference) · [Accept Current State](Accept-Current-State) · [Restore Managed State](Restore-Managed-State) · [Automatic Restore](Automatic-Restore) |
| **Firewall** | [What DROOL's Firewall Does](What-DROOLs-Firewall-Does) · [Before Enabling Enforcement](Before-Enabling-Enforcement) · [Firewall Modes](Firewall-Modes) · [Firewall Policy](Firewall-Policy) · [Topology View](Topology-View) · [Rules View](Rules-View) · [YAML View](YAML-View) · [Networks and CIDRs](Networks-and-CIDRs) · [Services and Ports](Services-and-Ports) · [Packs in Firewall Rules](Packs-in-Firewall-Rules) · [Applying the Firewall Policy](Applying-the-Firewall-Policy) · [Management Path Protection](Management-Path-Protection) · [Automatic Rollback Protection](Automatic-Rollback-Protection) · [Can A Reach B?](Can-A-Reach-B) · [Firewall Drift](Firewall-Drift) · [Emergency Override](Emergency-Override) · [Recovering From a Firewall Problem](Recovering-From-a-Firewall-Problem) |
| **Network Activity** | [What DROOL Can See](What-DROOL-Can-See) · [Shepherd vs SSH Visibility](Agent-vs-SSH-Visibility) · [Connection Details](Connection-Details) · [Internal vs External](Internal-vs-External) · [GeoIP and ASN](GeoIP-and-ASN) · [Policy Classification](Policy-Classification) · [Creating a Policy From Observed Traffic](Creating-a-Policy-From-Observed-Traffic) |
| **Security** | [Two-Factor Authentication](Two-Factor-Authentication) · [Re-authentication](Re-authentication) · [Users and Roles](Users-and-Roles) · [API Tokens](API-Tokens) · [Short-Lived SSH Certificates](Short-Lived-SSH-Certificates) · [Moving Hosts to SSH Certificates](Moving-Hosts-to-SSH-Certificates) · [SSH CA Rotation](SSH-CA-Rotation) · [Shepherd PKI](Shepherd-PKI) · [Taking the Agent Root CA Offline](Taking-the-Agent-Root-CA-Offline) · [Audit Log](Audit-Log) · [Remote Audit Copy](Remote-Audit-Copy) · [The Master Key](Master-Key) · [Key Rotation](Key-Rotation) |
| **Backup and recovery** | [Backup and Recovery](Backup-and-Recovery) · [What a Backup Contains](What-a-Backup-Contains) · [What a Backup Does Not Contain](What-a-Backup-Does-Not-Contain) · [Docker](Docker-Backup) · [Native Installation](Native-Installation-Backup) · [Podman](Podman-Backup) · [Verifying a Backup](Verifying-a-Backup) · [Restoring a Controller](Restoring-a-Controller) · [What Happens After Restore](What-Happens-After-Restore) · [Host Reconciliation](Host-Reconciliation) · [Recovering Without Credentials](Recovering-Without-Credentials) |
| **Troubleshooting** | [Troubleshooting](Troubleshooting) (start here) · [Setup Problems](Setup-Problems) · [Host Won't Connect](Host-Wont-Connect) · [SSH Host Key Changed](SSH-Host-Key-Changed) · [Authentication Failed](Authentication-Failed) · [Sudo Failed](Sudo-Failed) · [Shepherd Offline](Shepherd-Offline) · [Shepherd Incompatible](Shepherd-Incompatible) · [Package Manager Busy](Package-Manager-Busy) · [dpkg Was Interrupted](dpkg-Was-Interrupted) · [Service Won't Start](Service-Wont-Start) · [Firewall Apply Rolled Back](Firewall-Apply-Rolled-Back) · [Host Shows Unknown](Host-Shows-Unknown) · [Monitoring Is Stale](Monitoring-Is-Stale) · [Notification Failed](Notification-Failed) · [Run Outcome Unknown](Run-Outcome-Unknown) · [Restore Needs Attention](Restore-Needs-Attention) |
| **Reference** | [Glossary](Glossary) · [Status Meanings](Status-Meanings) · [Ports and Files](Ports-and-Files) · [Configuration](Configuration) · [Command Line](Command-Line) |

This guide describes DROOL as it is today, including its limits. For developers and the full technical
detail, see the project's [README](https://github.com/irnutsmurt/drool#readme).
