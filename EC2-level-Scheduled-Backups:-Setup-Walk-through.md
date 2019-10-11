## Setup

Enabling EBS backups happens in two parts: within the cloud-layer and within the EC2 to be backed up

### EBS Volume(s) Tasks

1. Identify the volumes attached to the EC2 to be backed up
1. If not planning to back up all of the attached EBS volumes, identify which of those volumes contain data that should be backed up
1. Tag each volume to be backed up with a key-name of `Consistency Group`
1. Provide a unique key-value for the `Consistency Group` key-name (e.g., `MyHostBackups`)

### EC2 Host Tasks

1. Login to the interactive-shell of the system in need of backup services
1. Escalate privileges to root (e.g., `sudo -i`)
1. Download the project contents to the system to be backed up. Use either of:
    - `git clone <PROJECT_URL>`.

        _Note: The preceding will require the `git` utility being present on the system_

    - `curl` or `wget` the project-ZIP URL (e.g., https://github.com/plus3it/LxEBSbackups/archive/master.zip)
1. If the `curl` or `wget` methods were used to download the project-ZIP, unpack the downloaded ZIP archive.

    _Note: This will require the `unzip` utility being present on the system_

1. Ensure that the installation-target directory exists and set with appropriate permissions (e.g., `install -Ddm 000755 /usr/local/bin -o root -g root`)
1. Copy all of the unpacked executables (the `.sh` and `.py` files, plus the `.env` file) from the downloaded/unpacked project-data location to either `/usr/local/bin` or `/usr/local/sbin`. A method like:

    ~~~
    for FILE in  /<PATH>/<TO>/LxEBSbackups/*.{sh,env}
    do
       install -bDm 000755 -o root -g root $FILE /usr/local/sbin/$( basename ${FILE} )
    done
    ~~~
1. Ensure the read- and execute-bits on each of the copied executables is set (e.g., `chmod a+rx` if allowing all system-users to make use of the tool or `chmod u+rx` if only allowing the root user to make use of the tool) as necessary
1. Create a 600-mode file in the `/etc/cron.d` directory (e.g., `install -bDm 000600 -o root -g root /dev/null /etc/cron.d/EBSbackupCreate`): this file will contain the execution-schedule for the backup-job.
1. Edit the file created in the previous step. Typical contents will resemble:

    ~~~
    # Script to automate the creation of EBS snapshots from target volumes
    SHELL=/bin/bash
    PATH=/sbin:/bin:/usr/sbin:/usr/bin:/usr/local/sbin
    MAILTO=

    45 4 * * * root SnapByCgroup.sh <CONSISTENCY_GROUP_NAME>

    ~~~

    In the immediately-above, the `cron` system would attempt to execute the backup each day at 04:45 system-local time. If one desires to execute at a different time or with different periodicity, one would alter the time-tokens on this line (see the `crontab` man pages). If one wished for the time to be relative to a different timezone, one could add the `CRON_TZ` variable (and a valid timezone-specification, such as `US/Eastern`) to the list of cron-variables in this file. Of further note:

    - The value of the `<CONSISTENCY_GROUP_NAME>` must match the key-value applied to the target EBSes in the previously-set `Consistency Group` EBS key-value tag
    - The value of the `PATH` statement must include the fully-qualified directory-path where the EBSbackups tools are installed
    - If receipt of email notifications is desired, change the value of the `MAILTO` statement from null to the email-address of the desired recipient.

        _Note: The designated-recipient(s) will only get notification if system-level email-relaying is properly configured_

## Verification

1. At the first available time after the EC2's `cron` job was configured to execute, check to see if any EBS backups are present. 

    Note: In a busy account, it may be helpful to filter the output. The snapshots created by the backup set a couple of uniquely-searchable values:

    - `Description`: This value will look like `<INSTANCE_ID>-bkup-<YYYYMMDDHHMM>` (e.g. `i-0ab5c117ade04c74a-bkup-201910111458`)
    - `Name`: This value will look like `AutoBack (<INSTANCE_ID>) <YYYY-MM-DD>` (e.g., `AutoBack (i-0ab5c117ade04c74a) 2019-10-11`)
    - `Snapshot Group`: This value will look like `<YYYYMMDDHHMM> (<INSTANCE_ID>)` (e.g., `201910111458 (i-0ab5c117ade04c74a)`)

1. If snapshots are found, "congratulations: your EC2 is backing itself up"
1. If snapshots are not found, futher investigation is recommended:
    1. Login to the interactive-shell of the system in need of backup services
    1. Escalate privileges to root (e.g., `sudo -i`)
    1. Check the contents of the `/var/log/cron` file - looking for entries matching the name of the script previously created in `/etc/cron.d`:
        1. If no entries are found, this likely means that `cron` wasn't running at the time the backup-task was scheduled to run:
            - Verify that the system was powered on during that period: if the EC2 is configured for regularly-scheduled shutdowns (as part of cost-containment) or reboots, there is a strong likelihood that the job failed to execute because the system was turned off
            - Verify that `cron` daemon is/has been online an functional during the time when the backup was scheduled
        1. If entries are found, see if anything helpful was logged
    1. Manually-execute the action-statement from the cron-job (e.g., if the cron job's task-line says `45 4 * * * root SnapByCgroup.sh MyEBSbackups`, set your shell's `PATH` to match that found in the cron job, then execute `SnapByCgroup.sh MyEBSbackups`