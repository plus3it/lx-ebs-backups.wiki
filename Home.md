Welcome to the LxEBSbackups wiki! This project seeks to provide a set of tools to facilitate using AWS's native EBS-snapshot capability to back-up and restore data-volumes or even entire EC2s. Included in this project are:


- `SnapByCgroup.sh` utility: a tool that allows ad hoc or scheduled (e.g., via `cron`) creation of EBS snapshots. Utility is executed _on_ a given EC2 and creates snapshots of selected EBSes attached to the run-from EC2
- `MaintSnaps.sh` utility: a tool to expire snapshots created by the `SnapByCgroup.sh` utility. Makes use of settings in the `commonVars.env` file.
- `commonVars.env` file: contains settings to modify behavior of the `SnapByCgroup.sh` and `MaintSnaps.sh` utilities
- `*_lambda.py` utilities: Lambda functions to do from the CSP-level that the `SnapByCgroup.sh` and `MaintSnaps.sh` utilities do from the instance-level.
- `*_.tmplt.json` files: JSON-formatted templates used to deploy the `*_lambda.py` Lambda functions and associated dependencies.
- `Reconstitute.py` utility: a tool to fully automate the recovery of EC2s backed up via the `SnapByCgroup.sh` EC2-utility, the `BulkSnap_lambda.py` Lambda function or other utilities that snapshot EBS-volumes (so long as the snapshots are tagged with attributes that allow mapping of the original host's EBS attachment-points, instance-IDs and availability-zones).

While each of the above comes with a README file in the main code-project, this Wiki is meant to provide more fully-fleshed discussions of the utilities' usage, capabilities and limitations.