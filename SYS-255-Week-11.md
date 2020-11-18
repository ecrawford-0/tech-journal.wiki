
## How to add an Active Directory User via powershell
1. Open powershell as an administrator 
2. enable the AD cdmlet with the command `Import-Module ActiveDirectory`
3. To list out syntax for the module run the command `Get-Command New-ADUser –Syntax`
4. To create a new user run the command `New-ADUser new_user_name`
5. To create a new ADgroup run the command `New-ADGroup new_group_name`
6. To create a new ADgroup, and create a new ADUser and add them to the newly created group, and then print confirmation of this all run this script ``

## How to list the names of all AD users
Run the command `Get-ADUser -Filter * -Properties samAccountName | select samAccountName`