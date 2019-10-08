The following is typical output from an auto-recovery where final power-on has been requested:

~~~
Making sure requesed AMI is valid...
        Requested AMI is valid

Validating list of security-groups

Building resources in: us-east-1c

Creating gp2 volume from snap-09b4167ee8b9c7555... vol-0dad06739e608073d
Creating gp2 volume from snap-063c6f4d943c9ed56... vol-00005c9b661fc9e1a
Creating gp2 volume from snap-0d9b0cf9cfc7a876e... vol-05b9127b4557e414a
Creating gp2 volume from snap-0e39bc04284b5d5ae... vol-056f35835788ad799
Creating gp2 volume from snap-029647dd0c687a8af... vol-030d462b7119ae3d3
Creating gp2 volume from snap-0cebe4207ee840e3c... vol-0e1a0de50b4abbe55

Launched instance (i-07a3aa5ceab30829c): pending
Waiting for i-07a3aa5ceab30829c to reach online... pending
Waiting for i-07a3aa5ceab30829c to reach online... TRANSITIONING
Waiting for i-07a3aa5ceab30829c to reach online... initializing
[…elided…]
Waiting for i-07a3aa5ceab30829c to reach online... initializing
Waiting for i-07a3aa5ceab30829c to reach online... ok

Requesting stop of i-07a3aa5ceab30829c... stopping
Waiting for i-07a3aa5ceab30829c to reach offline... stopping
Waiting for i-07a3aa5ceab30829c to reach offline... stopping
Waiting for i-07a3aa5ceab30829c to reach offline... stopped

Detaching volume vol-0a8b2a3e44a1041f1 from instance i-07a3aa5ceab30829c...
Volume vol-0a8b2a3e44a1041f1 is still in-use...
Volume vol-0a8b2a3e44a1041f1 successfully detached

Cleaning up volume vol-0a8b2a3e44a1041f1...
Waiting for vol-0a8b2a3e44a1041f1 to die...
[…elided…]
Waiting for vol-0a8b2a3e44a1041f1 to die...
Successfully deleted vol-0a8b2a3e44a1041f1

Getting ready to attach reconstituted EBS volumes
Attaching vol-0dad06739e608073d to i-07a3aa5ceab30829c at /dev/sda1...
Attaching vol-00005c9b661fc9e1a to i-07a3aa5ceab30829c at /dev/sdh...
Attaching vol-05b9127b4557e414a to i-07a3aa5ceab30829c at /dev/sdf...
Attaching vol-056f35835788ad799 to i-07a3aa5ceab30829c at /dev/sdi...
Attaching vol-030d462b7119ae3d3 to i-07a3aa5ceab30829c at /dev/sdg...
Attaching vol-0e1a0de50b4abbe55 to i-07a3aa5ceab30829c at /dev/sdj...

Attaching security-groups to recovery-instance [i-07a3aa5ceab30829c]... Success

Injecting userData into recovery-instance

Requesting final power-on of i-07a3aa5ceab30829c... pending
Waiting for i-07a3aa5ceab30829c to reach online... pending
Waiting for i-07a3aa5ceab30829c to reach online... pending
Waiting for i-07a3aa5ceab30829c to reach online... initializing
[…elided…]
Waiting for i-07a3aa5ceab30829c to reach online... initializing
Waiting for i-07a3aa5ceab30829c to reach online... ok
Attach to recovery-instance at ip-192-168-155-132.ec2.internal (192.168.155.132)
~~~