# Group and contact SOA

## Convert to cloud

Select groups or contacts and press `C`. The tool calls the Graph `onPremisesSyncBehavior` endpoint and sets `isCloudManaged` to `true`.

For groups this moves the whole object, not just Exchange attributes. After conversion:

- Distribution lists and mail-enabled security groups are managed in Exchange Online. Membership, delivery settings, and moderation are edited there.
- The group object in AD no longer feeds changes to the cloud. Connect Sync marks it as blocked from sync.
- Nested groups inside the converted group stay on-premises. Convert the lowest nested group first and work upward.
- The AD copy still exists. It becomes stale unless you set up Cloud Sync group provisioning, or you delete the AD object when nothing depends on it.

For contacts the same mechanism applies. After conversion you edit the contact in Exchange Online.

## Forward audit

Press `V` before converting groups. The audit checks whether any members are cloud-only users or nested groups that would be dropped or left behind. Findings go to a CSV file.

## Roll back to on-premises

Press `O`. The tool sets `isCloudManaged` to `false`. The status badge changes to `Pending`. The rollback finishes only after the next Connect Sync or Cloud Sync cycle runs and takes ownership. Force it with `Start-ADSyncSyncCycle` on the sync server.

The tool blocks group rollback if it finds cloud-only user members. Those members would disappear when AD takes over. Remove them first, or type the confirmation word `ROLLBACK` if you accept the loss.
