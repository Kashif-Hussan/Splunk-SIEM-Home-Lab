# Detection 01: RDP Brute Force

## Detection Objective

Identify repeated failed Remote Desktop logon
attempts against Windows Server 2022.

## Data Source

Windows Security Event Logs.

## Event ID

4625 - Failed logon.

## Logon Type

10 - RemoteInteractive.

## Detection Threshold

Five or more failed attempts within five minutes.

## Severity

Medium. Escalate based on source, target,
frequency, and surrounding activity.

## Detection Query

See:
../spl-queries/rdp-brute-force-detection.spl

## Investigation Steps

1. Identify the source IP address.
2. Identify the targeted account.
3. Review the failed attempt count.
4. Check for subsequent successful logons.
5. Review related Windows and Sysmon events.

## False Positive Considerations

- Users entering incorrect passwords.
- Misconfigured RDP clients.
- Authorized administrative testing.

## MITRE ATT&CK

T1110.001 - Password Guessing.
T1021.001 - Remote Desktop Protocol.
