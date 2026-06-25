# Windows Server RDS Learning Path 35 — Restrict RDS Access with Security Groups

**Level:** Advanced · **Module:** 35/70

## Goal
Enforce least-privilege RDS access through dedicated domain groups and collection scope.

## Setup
1. Record current collection user groups and local Remote Desktop Users membership.
2. Remove broad access such as Domain Users.
3. Assign only `CORP\GG-RDS-Users` to the collection.
4. Manage any local group membership through the approved GPO.
5. Test an allowed user and a user outside the group.
6. Review nested membership and refresh tokens.

```powershell
Get-RDSessionCollectionConfiguration -CollectionName 'RDS-Lab-Desktop' `
 -ConnectionBroker 'RDS01.corp.lab' | Select-Object CollectionName,UserGroup
Get-LocalGroupMember 'Remote Desktop Users'
Get-ADGroupMember GG-RDS-Users -Recursive
whoami.exe /groups
```

## Evidence
Store collection scope, local group state, nested membership, allowed/denied tests and audit events under `evidence/`.

## Troubleshooting
Unexpected access usually comes from nested groups or local membership. Denial for a valid member may require token refresh or user-right review.

## Security
Use dedicated groups with owners and review dates. Avoid individual user assignments.

## Rollback
Restore the recorded group scope only through the approved collection/GPO change.

## Next
`Windows-Server-RDS-Learning-Path-36-Remove-Domain-Admins-from-RDS-User-Access`
