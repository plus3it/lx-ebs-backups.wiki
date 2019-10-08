# Background

The `Reconstitute.py` utility is designed to facilitate the recovery of a failed EC2 from previously-taken EBS snapshots. This utility is implemented in Python3 - primarily using the AWS-published [Boto3 libraries](https://boto3.readthedocs.io/). 

These utilities _should_ work on any platform that is able to run the Python3 interpreter. That said, the utility has only specifically been verified to run from Enterprise Linux 7 (CentOS) hosts and Windows via Cygwin - using the Python 3.6 interpreter.

# Procedure

Identify the snapshot or snapshot-group from which to create a restore. 