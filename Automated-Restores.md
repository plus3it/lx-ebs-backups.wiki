# Background

The `Reconstitute.py` utility is designed to facilitate the recovery of a failed EC2 from previously-taken EBS snapshots. This utility is implemented in Python3 - primarily using the AWS-published [Boto3 libraries](https://boto3.readthedocs.io/). 

These utilities _should_ work on any platform that is able to run the Python3 interpreter. That said, the utility has only specifically been verified to run from Enterprise Linux 7 (CentOS) hosts and Windows via Cygwin - using the Python 3.6 interpreter.

# Procedure

## Information-gathering

The recovery script expects several inputs. The following will help you provide the necessary script-inputs:

- Identify the search-string used to identify a single snapshot or snapshot-group from which to create a restore. Candidate EBS-snapshots _must_ have a specific set of keys/values applied (see _[[Recoverable Snapshots|Recoverable Snapshots]]_ document for list of minimum acceptable tagged-attributes).
- Identify an AMI-ID to use as the "base" for the recovery-instance
- Identify a valid provisioning-key to associate to the recovery-instance
- Identify a desired instance-type to use for the recovery-instance
- Identify the subnet-ID to deploy the recovery-instance into
- Identify the security-group or list of security-groups to apply to the recovery-instance. Zero-to five security-groups may be requested. Any groups specified beyond five will be omitted.
- Identify desired userData content to inject into the recovery-instance. 

    _Note: only Linux EC2s will execute this content at first-power-up._

- Identify whether the recovery-instance  should be powered up at the end of the recovery instance.

Unless otherwise noted, the recovery-script will validate any supplied input-values

## Environment Setup

As noted previously, the recovery tool is implemented in Python3:
- Ensure that a Python3 interpreter is installed
- If more than one Python interpreter is installed (typical on EL6 or EL7), ensure that a Python3 interpreter is earlier in the `${PATH}` than any other Python interpreters

Ensure that the `argparse` and `boto3` libraries are present and available to the Python3 interpreter (e.g., `pip3 install --user argparse boto3`).

The recovery tool requires that the invoking shell-environment already be configured to work with the target AWS region. This means that either `aws --configure` needs to have been run, the requisite `AWS_*` environment variables set up or an appropriate instance-role applied to the instance from which the utility will be run. One of the former two methods must be used if not executing the recovery from an AWS-hosted instance. If the environment is not adequately set up, the script will exit immediately

## Execution

