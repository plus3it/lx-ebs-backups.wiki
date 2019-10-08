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

A typical execution of the tool will look like:

~~~
$ python3 ./Reconstitute.py -a ami-0a3bc2f18f51ef379 -k RecoveryUser \
   -t t2.micro -s subnet-03077fdc5fe6d1ba0 -x sg-00268d40fb634d09e \
   -e gp2 -n 'Reconstitute: i-07a3aa5ceab30829c' \
   --alt-search-tag Name -S 'Nightly-i-07a3aa5ceab30829c-201910080545' \
   --alt-ec2-tag 'Source Instance Id' --alt-device-tag 'From Device' \
   -U /tmp/userData.mixed -P
~~~

And will result in run-output similar to that found in the _[[Example Recovery]]_ document

To explain the above invocation:

- The CentOS 7-based host the tool was run from has both Python 2.7 and 3.6 installed. Explicitly prepending the line with `python3` ensures that the value of the `${PATH}` environment-variable does not matter to this invocation of the tool.
- The `-a` flag is used to tell the tool what AMI ID to use to create the recovery-instance from (must be valid for the region)
- The `-k` flag is used to tell the tool what (SSH) provisioning-key to use for the recovery-instance. Note that:
    - For Linux recovery-instances, will cause the provisioning key to be populated into the default-user's `${HOME}/.ssh/auhorized_keys` file
    - For Windows recovery-instances, this has no effect (without significant manual-intervention at the end of the recovery process)
- The `-t` flag (optional: default is `t3.large`) is used to tell the tool what instance-type to use to build the recovery-instance
- The `-s` flag is used to tell the tool what subnet to deploy the recovery-instance into
- The `-x` flag is used to tell the tool what security-group(s) to apply to the recovery instance. A single value or multiple values may be supplied by using a comma-delimited string
- The `-e` flag (optional: default is `gp2`) is used to tell the tool what EBS volume-type to create from the selected snapshot(s)
- The `-n` flag (optional: default is null) is used to tell the tool what `Name` tag to apply to the recovery-instance
- The `-S` flag is used to tell the tool what string to search for to identify EBS-snapshot(s) from which to recover
- The `-P` flag is a boolean. Its presence tells the tool to power on the recovery-instance at the end of the recovery-process
- The `-U` flag (optional) is used to tell the tool the location of a file containing userData to inject into the recovery-instance. Alternately:
    - If the `-u` flag is specified, the tool will attempt to clone userData from the instance from which the EBS-snapshots were created
    - If neither the `-U` nor `-u` flags are specified, no userData will be injected into the recovery-instance

    Note: the `-U` nor `-u` flags are mutually exclusive. Attempts to specify both will cause the script to abort.