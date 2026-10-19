# Backup and recovery

DROOL keeps everything it knows (your hosts, their trusted keys, Packs, users, encrypted
credentials, run history, the audit log, firewall policies, schedules, Desired State, settings) in
one small database in its data folder. A backup is one file containing that database, DROOL's TLS
certificate and its configuration file, if you have one.

Two facts matter more than anything else on this topic:

1. **DROOL doesn't make backups on a schedule or copy them anywhere.** You run `drool backup`
   yourself, or from cron, a systemd timer or your backup tool, and you keep the files somewhere
   other than the controller.
2. **A backup doesn't contain the master key** (`master.key`), which encrypts your stored
   passwords and SSH keys. Without the key, a backup restores everything *except* those secrets.
   Keep a copy of the key, apart from the backups. See [The Master Key](Master-Key).

## The pages in this section

| If you want to… | Read |
|---|---|
| Know what is and isn't in a backup | [What a Backup Contains](What-a-Backup-Contains) · [What a Backup Does Not Contain](What-a-Backup-Does-Not-Contain) |
| Understand the master key | [The Master Key](Master-Key) |
| Make a backup | [Docker Backup](Docker-Backup) · [Native Installation Backup](Native-Installation-Backup) · [Podman Backup](Podman-Backup) |
| Check a backup is good, without restoring it | [Verifying a Backup](Verifying-a-Backup) |
| Restore after a disaster, or move DROOL to another machine | [Restoring a Controller](Restoring-a-Controller) |
| Understand what DROOL does right after a restore | [What Happens After Restore](What-Happens-After-Restore) · [Host Reconciliation](Host-Reconciliation) |
| Recover when the master key is lost | [Recovering Without Credentials](Recovering-Without-Credentials) |

## A sensible routine

1. **Once, now:** copy `master.key` to a password manager or an encrypted USB stick
   ([how](Master-Key#keeping-a-copy)).
2. **Every night:** make a backup and copy it off the controller. On a native installation that's one
   line in root's crontab, but only once root can copy to your backup machine over SSH without a
   password and you've tested that copy by hand:
   [Native Installation Backup](Native-Installation-Backup#copy-it-off-the-controller) shows all
   three steps. With Docker or Podman: [Docker Backup](Docker-Backup#every-night-automatically),
   [Podman Backup](Podman-Backup#every-night-automatically). Backups are safe to make while DROOL
   runs. Delete old ones from time to time; DROOL doesn't.
3. **Now and then:** check a backup with `drool backup verify` ([Verifying a Backup](Verifying-a-Backup)).
4. **Before every update:** make a backup ([Updating DROOL](Updating-DROOL)).

**Settings → System** shows the backup commands for your kind of installation and, in
[Secure Your Installation](Secure-Your-Installation), when the newest backup in DROOL's own data
folder was made.

![Settings → System → Backup and restore: what a backup contains, the commands for Docker, Podman and a native installation, the reminder about the master key, and drool backup verify](images/system-backup-commands.png)

## When something goes wrong

| Situation | What to do |
|---|---|
| The controller machine is gone | Install DROOL on another machine and, before setting it up, restore your latest backup with the master key you kept ([Restoring a Controller](Restoring-a-Controller)). Start it, point the name or address Shepherds use at it if it changed, then work through **Settings → System → Restore** ([What Happens After Restore](What-Happens-After-Restore)) |
| The master key is lost | DROOL refuses to start with a missing or wrong key. Restore the latest backup without its credentials; everything else comes back ([Recovering Without Credentials](Recovering-Without-Credentials)) |
| A restore was interrupted | DROOL refuses to start and says so. `drool restore --recover` puts the previous installation back ([commands](Restoring-a-Controller#if-something-goes-wrong)) |
| After a restore, hosts are *Ahead of DROOL*, *Needs attention*, *Update required* or *Blocked* | **Settings → System → Restore** explains each one ([What Happens After Restore](What-Happens-After-Restore)) |
| After a restore, Shepherds can't connect, because the Shepherd CA was replaced after the backup was made | Issue a new intermediate CA with the offline root key (**Shepherds → Trust (PKI)**, or `drool agent-ca rotate --root-key FILE`): its trust manifest supersedes the one the Shepherds hold ([Shepherd PKI](Shepherd-PKI)) |
| An update went wrong | [Going back](Updating-DROOL#if-something-went-wrong-going-back) |
| The audit history failed verification | [If verification fails](Audit-Log#if-verification-fails) |
| A Shepherd was compromised | Revoke it (in its host's **Management** section, or under **Shepherds**), and enroll it again after reinstalling the host. If you later restore an older backup, revoke it again: Shepherds older than M16 don't report a revocation made after the backup |
| The master key may have leaked | Rotate it ([Key Rotation](Key-Rotation)), and keep the saved previous key with the older backups, offline |

These situations need a person on purpose: DROOL won't guess which side of a disagreement is right,
roll a host back to an old backup, or repeat an operation whose outcome it can't know.

## Other things worth keeping

- **The Agent Root CA key**, once you've exported it from the controller (a different secret, for a
  different job): see [Taking the Agent Root CA Offline](Taking-the-Agent-Root-CA-Offline).
- **Your own release-signing key** for custom Shepherd releases, if you made one ([Updating Shepherds](Updating-Shepherds#custom-releases)).

Both should be kept offline, and separately from the backups.

## Next

**Make your first backup now**, the way your DROOL is installed: [Docker Backup](Docker-Backup) · [Native Installation Backup](Native-Installation-Backup) · [Podman Backup](Podman-Backup).
