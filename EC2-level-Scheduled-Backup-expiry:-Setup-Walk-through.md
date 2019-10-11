## Background

Snapshot-based backups are incremental in nature. Per-snapshot storage-costs are based on the snapshot-to-snapshot size-deltas. This means that the financial-costs associated with each additional snapshot is small tend to be small - particularly for systems with very low data change-rates. However, when you have dozens or hundreds of systems creating snapshots that are never cleaned up, the costs do mount up. Further, managing snapshots becomes a very slow and unweildy process and even things like checking "how many snapshots do I have out there and how much space are they chewing up" becomes _very_ slow over time (e.g., queries can take minutes rather than seconds to perform). Therefore, if one has set up one or more EC2s to perform regular snapshot backups, it is highly-recommended that one also set up backup expiry. 

## Procedure 

Expiry setup is nearly identical to the [snapshot setup](../wiki/EC2-level-Scheduled-Backups:-Setup-Walk-through) task. The primary differences are:
- The file in the `/etc/cron.d` directory should have a different name (e.g., `/etc/cron.d/EBSbackupExpire`)
- The contents of the file in the `/etc/cron.d` directory should be slightly-modified. For example, change:

    ~~~~
    45 4 * * * root SnapByCgroup.sh <CONSISTENCY_GROUP_NAME>
    ~~~~

    to: 

    ~~~~
    45 3 * * * root MaintSnaps.sh
    ~~~~

The easy method is simply to copy the snapshot cron-file to create the expiry cron-file, then edit the copied file.

By default, snapshots older than seven days are deleted by the `MaintSnaps.sh` script. If this age is either too long or too short, modify the `<INSTALL_DIR>/commonVars.env` file, changing:

    DEFRETAIN="7"

to: 

    DEFRETAIN="<NEW_VALUE>"

## Note

Because the `MaintSnaps.sh` script _only_ looks for snapshots created via the `cron` subsystem, if one has previously used the snapshot-creation tool interactively, snapshots resultant of that activity will need to be manually expired.