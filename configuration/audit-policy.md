# Windows Audit Policy Configuration

## Objective

Enable Windows auditing to capture successful
and failed logon activity.

## Command

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
