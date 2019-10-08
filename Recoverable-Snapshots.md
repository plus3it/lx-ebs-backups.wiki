# Mandatory Attributes

Recoverable EBS-snapshots must be have the following tags &ndash; or equivalent &ndash; applied:

| Tag Key  | Value |
| ------------- | ------------- |
| Snapshot&nbsp;Group  | A uniquely-identifiable string. If restoring from a group of EBS snapshots, _all_ such snapshots must share a common string-value |
| Original&nbsp;Attachment | What device-name the EBS was originally attached to the source EC2 instance. This value _must be unique_ within any snapshot-group identified vi the `Snapshot Group` tag. For Linux EC2s, this value will typically take the form of a pathed-value like `/dev/sdX` or `/dev/xvdX`. For Windows EC2s, this will typically take the form of a non-pathed value like `xvdX` for secondary EBSes and a pathed-value like `/dev/sda1` for root EBSes.  |
| Original&nbsp;Instance | A string indicating the instance-ID of the source EC2. |

Note that the above Tag _Keys_ are defaults. Each may be overridden - so long as the keys' values are equivalent to that outlined in the table above.

- `--alt-search-tag`: Use this flag to override use of the `Snapshot Group` as default search-tag
- `--alt-device-tag`: Use this flag to override use of the `Original Attachment` as a default attribute-tag
- `--alt-ec2-tag`: Use this flag to override use of the `Original Instance` as a default attribute-tag