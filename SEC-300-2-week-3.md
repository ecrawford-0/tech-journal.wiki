# Introduction
For this week the focus changed from hardening linux systems to hardening a windows system.

# Change password policy
-  Password policy strengthening. To view the current password policy run the command
```
net accounts
```
To edit the password policy, in the search bar type 
```
local security policy
```

Then under `Account Policies` select `Password Policy`
![password-policies](https://user-images.githubusercontent.com/61421800/127722780-2486864c-580a-4c7c-bc47-b6e295a7f2cc.PNG)


Change the password policy so that 
- `24` passwords are remembered
- maximum password age is `180` days
- minimum password age is `14` days
- minimum password length is `12` characters 
- password complexity requirements is `enabled`
- store passwords using reverse encryption is `disabled` 

Then when running the `net accounts` command again, it will reflect the new changes

## Account lockout policy 

First enabled the threshold from 0 invalid logon attempts to 5 invalid login attempts. Then set the lockout to 15 minutes, if 30 minutes is too long.
Again after running the `net accounts` command this will show the new lockout policy as well.

## Audit policy 

Under `Local Policies` select `Audit Policy`. Turn on the following

- Audit account logon events `success, failure`
- Audit account management `Success, failure`
- Audit directory service access `depends on company policy`
- Audit logon events `success, failure`
- Audit object events `depends on company policy`
- Audit policy change `success, failure`
- Audit privilege use ` success, failure`
- Audit process tracking `depends on company policy`
- Audit system events `depends on company policy`

continuing at 10:30

## Windows hardening

