# Active Directory Home Lab

Windows Server 2025 on VirtualBox, domain corp.local.

## What I did
- Created OUs: IT, HR, Finance, Sales
- Created 14 user accounts
- Created department security groups and added members
- Set password policy: minimum length 8, history 5
- Set account lockout after 5 failed attempts

## Problem I fixed
The password policy allowed had no minimum password length.
I updated the Default Domain Policy and verified
it with `net accounts`.
