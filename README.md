# Splunk SIEM Home Lab

## Windows Security Monitoring & RDP Brute Force Detection

<p align="center">   <strong>A Practical Security Operations Center (SOC) Home Lab Project</strong> </p>

<p align="center">   <img src="https://img.shields.io/badge/SIEM-Splunk%20Enterprise-black?logo=splunk" />   <img src="https://img.shields.io/badge/OS-Windows10-blue" />   <img src="https://img.shields.io/badge/Endpoint-Sysmon-orange" />   <img src="https://img.shields.io/badge/Language-SPL-green" />   <img src="https://img.shields.io/badge/Virtualization-VirtualBox-blue" />   <img src="https://img.shields.io/badge/Focus-SOC%20Analyst-red" /> </p>


# 1. Project Overview

This project demonstrates the deployment and configuration of a Security Information and Event Management (SIEM) solution using Splunk Enterprise in an isolated VirtualBox home lab.

The primary objective is to simulate a real-world SOC monitoring environment in which security logs are collected, centralized, analyzed, and investigated to identify suspicious activities.

The lab uses Windows-10 as the monitored endpoint, Sysmon for enhanced endpoint visibility, and Splunk Universal Forwarder for log collection and forwarding to Splunk Enterprise.

The main detection use case focuses on identifying repeated failed Remote Desktop Protocol (RDP) authentication attempts using Windows Security Event ID 4625.

The project demonstrates an end-to-end security monitoring workflow:

* SIEM deployment and configuration.
* Centralized Windows log collection.
* Endpoint monitoring using Sysmon.
* NSPL-based security event analysis.
* RDP brute-force detection.
* SOC dashboard development.
* Security alert configuration and validation.
* Incident investigation and documentation.

Project Type: Cybersecurity / SOC Home Lab
Primary Focus: SIEM Operations and Detection Engineering
Environment: Isolated VirtualBox Network


# 2. Project Objectives

1.The main objectives of this project are:

2.Deploy Splunk Enterprise as a centralized SIEM platform.

3.Configure Splunk Universal Forwarder to transmit Windows logs.

4.Enable Windows Security auditing for authentication monitoring.

5.Install Sysmon to capture endpoint process and network telemetry.

6.Collect and analyze Windows Security and Sysmon events.

7.Develop SPL queries to investigate suspicious activities.

8.Detect repeated failed RDP authentication attempts.

9.Build a security monitoring dashboard.

10.Configure alerts for suspicious authentication activity.

11.Document findings using SOC investigation practices.


# 3. Lab Architecture

The following architecture represents the lab environment and security event collection pipeline.

```text
                 VIRTUALBOX
              HOST-ONLY NETWORK
                192.168.56.0/24
                       |
          +------------+------------+
          |                         |
          v                         v
  +----------------+       +----------------------+
  |  KALI LINUX    |       |  WINDOWS 10
  |                |       |                      |
  | Splunk         |       | Sysmon               |
  | Enterprise     |       | Windows Security     |
  |                |       | Event Logs           |
  | SIEM Server    |       |                      |
  |                |       | Splunk Universal     |
  | SPL Search     |       | Forwarder            |
  +----------------+       +----------------------+
          ^                         |
          |                         |
          |     TCP PORT 9997       |
          +-------------------------+
                       |
                       v
              +----------------+
              | SPLUNK INDEXER |
              |                |
              | Log Collection |
              | Event Analysis |
              +----------------+
                       |
                       v
              +----------------+
              | SPL DETECTIONS |
              |                |
              | Failed Logins  |
              | Successful     |
              | Logins         |
              | Sysmon Events  |
              +----------------+
                       |
                       v
              +----------------+
              | SOC DASHBOARD  |
              |                |
              | Visualizations |
              | Alerts         |
              | Investigation  |
              +----------------+
```


## Log Collection Workflow

* Windows 10 generates authentication and system events.

* Sysmon captures endpoint process and network telemetry.

* Splunk Universal Forwarder collects configured Windows event channels.

* Events are forwarded to Splunk Enterprise over TCP port 9997.

* Splunk indexes the incoming events.

* SPL queries identify suspicious authentication and endpoint activity.

* Dashboard visualizations display security monitoring results.


## 4. Technologies and Tools

| Technology                 | Purpose                                    |
| -------------------------- | ------------------------------------------ |
| Oracle VirtualBox          | Virtualization platform                    |
| Kali Linux                 | SIEM host                                  |
| Windows 10                 | Monitored endpoint                         |
| kali Linux                 | security testing environment
| Splunk Enterprise          | SIEM platform                              |
| Splunk Universal Forwarder | Log collection and forwarding              |
| Microsoft Sysmon           | Endpoint telemetry                         |
| Windows Event Viewer       | Security event investigation               |
| PowerShell                 | Windows administration                     |
| SPL                        | Security log analysis and detection        |


## 5. Environment and Network Configuration

### Virtual Machine Configuration

| Component              | Configuration       |
| ---------------------- | ------------------- |
| SIEM Machine           | Kali Linux          |
| Monitored Endpoint     | Windows 10          |
| Hypervisor             | Oracle VirtualBox   |
| Network Adapter        | Host-Only           |
| Network Subnet         | 192.168.56.0/24     |
| Windows 10 IP          | 192.168.56.104      |
| Kali IP                | 192.168.56.102      |
| Splunk Web Port        | 8000                |
| Splunk Receiving Port  | 9997                |
| Windows Security Index | main                |
| Sysmon Index           | main                |


### Network Connectivity Verification

Windows-to-Splunk connectivity was checked using PowerShell:

```powershell
Test-NetConnection YOUR_KALI_IP -Port 9997
```

Expected result:

```text
TcpTestSucceeded : True
```

Splunk receiving port verification on Kali:

```bash
sudo ss -tulpn | grep 9997
```

### Splunk Web Access

```text
http://localhost:8000
```

## 6. Implementation Steps

### Step 1: Configure the VirtualBox Environment

- Create Kali Linux and Windows 10 virtual machines.
- Configure both virtual machines with Host-Only networking.
- Verify network connectivity between the machines.
- Confirm the IP addresses of both systems.

### Step 2: Install and Configure Splunk Enterprise

Install Splunk Enterprise on the Kali Linux machine.

Verify Splunk status:

```bash
sudo /opt/splunk/bin/splunk status
```

Start Splunk if required:

```bash
sudo /opt/splunk/bin/splunk start
```

Access Splunk Web through port 8000.

### Step 3: Configure Splunk Receiving

Enable receiving on TCP port 9997.

Navigate to:

Settings → Forwarding and Receiving → Configure Receiving.

Configure the receiving port:

```text
9997
```

Verify that the receiving port is listening.

### Step 4: Install Splunk Universal Forwarder

Install Splunk Universal Forwarder on Windows 10.

Verify the service:

```powershell
Get-Service SplunkForwarder
```

Configure the Splunk receiving destination:

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"

.\splunk.exe add forward-server YOUR_KALI_IP:9997
```

Verify the destination:

```powershell
.\splunk.exe list forward-server
```

### Step 5: Enable Windows Security Event Collection

Configure Windows audit policies to monitor successful and failed authentication events.

Example:

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

Configure the Universal Forwarder input file:

**inputs.conf**

```ini
[WinEventLog://Security]
disabled = 0
index = main
renderXml = true

[WinEventLog://System]
disabled = 0
index = main

[WinEventLog://Application]
disabled = 0
index = main
```

### Step 6: Install and Configure Sysmon

Download Sysmon from Microsoft Sysinternals.

Official resource:

[https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

Install Sysmon:

```powershell
.\Sysmon64.exe -accepteula -i
```

Configure Sysmon event collection in Universal Forwarder inputs:

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = main
renderXml = true
```

Restart the Universal Forwarder service:

```powershell
Restart-Service SplunkForwarder
```

### Step 7: Verify Log Collection

Search for incoming events:

```spl
index=*
| stats count by index, sourcetype, host
```

Verify Windows Security events:

```spl
index=main
| stats count by EventCode
```

Verify Sysmon events:

```spl
index=main
| stats count by sourcetype
```

### Step 8: Generate Controlled Test Events

Use a dedicated lab test account to generate a small number of failed RDP authentication events.

Investigate the events using Windows Event Viewer.

Filter Security logs using Event ID:

```text
4625
```

Verify that the same events are available in Splunk.

All testing is restricted to the authorized isolated home lab.


# 7. SPL Detection Queries

This section contains the primary SPL queries used for security monitoring and investigation.

**Note:** The examples assume the `main` index and typical Windows Security field extraction. Field names and sourcetypes may differ depending on the Universal Forwarder configuration. Verify them against actual events before using the searches.

### Query 1: Monitor Windows Security Events

```spl
index=main sourcetype="WinEventLog:Security"
| head 50
```

**Purpose:** Display recent Windows Security events.

### Query 2: Count Windows Events by Event ID

```spl
index=main EventCode=*
| stats count by EventCode
| sort - count
```

**Purpose:** Identify the most frequently generated Windows event types.

### Query 3: Detect Failed Login Attempts

```spl
index=main EventCode=4625
| table _time host Account_Name
        Source_Network_Address Logon_Type
| sort - _time
```

**Purpose:** Investigate failed authentication attempts.

### Query 4: Monitor Successful Logins

```spl
index=main EventCode=4624
| table _time host Account_Name
        Source_Network_Address Logon_Type
| sort - _time
```

**Purpose:** Identify successful authentication activity.

### Query 5: Identify Top Failed Login Source IPs

```spl
index=main EventCode=4625
| stats count as Failed_Attempts
    by Source_Network_Address
| sort - Failed_Attempts
```

**Purpose:** Identify source addresses associated with repeated authentication failures.

### Query 6: Detect Repeated Failed RDP Logins

```spl
index=main EventCode=4625 Logon_Type=10
| eval src=coalesce(Source_Network_Address, IpAddress)
| eval user=coalesce(Account_Name, TargetUserName)
| bin _time span=10m
| stats count as Failed_Attempts
    by _time src user
| where Failed_Attempts >= 5
| sort - Failed_Attempts
```

**Purpose:** Identify five or more failed RemoteInteractive authentication attempts from the same source against the same account within a ten-minute time window.

### Query 7: Visualize Failed Login Activity

```spl
index=main EventCode=4625
| timechart span=5m count
```

**Purpose:** Identify spikes in failed authentication activity.

### Query 8: Monitor Sysmon Process Creation

```spl
index=main EventCode=1
| table _time host Image ParentImage User CommandLine
| sort - _time
```

**Purpose:** Investigate process execution and parent-child relationships.

### Query 9: Monitor Sysmon Network Connections

```spl
index=main EventCode=3
| stats count by DestinationIp DestinationPort
| sort - count
```

**Purpose:** Monitor network connection telemetry.

### Query 10: Monitor DNS Queries

```spl
index=main EventCode=22
| stats count by QueryName
| sort - count
```

**Purpose:** Review DNS query activity.



# 8. Detection Use Cases

### Detection 01: Repeated Failed RDP Authentication

| Attribute       | Details                              |
| --------------- | ------------------------------------ |
| Detection Name  | Repeated Failed RDP Login            |
| Data Source     | Windows Security Logs                |
| Event ID        | 4625                                 |
| Logon Type      | 10                                   |
| Detection Logic | Five or more failures in ten minutes |
| Severity        | Medium – configurable                |
| Objective       | Identify potential password guessing |

**Investigation steps:**

1. Identify the source IP address.
2. Identify the targeted account.
3. Review the authentication timestamps.
4. Examine the failure reason.
5. Correlate with successful logins.
6. Determine whether the activity is authorized or suspicious.

### Detection 02: Successful Login Monitoring

| Attribute      | Details                              |
| -------------- | ------------------------------------ |
| Detection Name | Successful Authentication Monitoring |
| Data Source    | Windows Security Logs                |
| Event ID       | 4624                                 |
| Objective      | Monitor successful account access    |

### Detection 03: Suspicious Process Monitoring

| Attribute      | Details                                  |
| -------------- | ---------------------------------------- |
| Detection Name | Process Execution Monitoring             |
| Data Source    | Sysmon                                   |
| Event ID       | 1                                        |
| Objective      | Investigate unexpected process execution |

### Detection 04: Network Connection Monitoring

| Attribute      | Details                          |
| -------------- | -------------------------------- |
| Detection Name | Endpoint Network Monitoring      |
| Data Source    | Sysmon                           |
| Event ID       | 3                                |
| Objective      | Review endpoint network activity |



# 9. SOC Security Monitoring Dashboard

A centralized dashboard was designed to provide visibility into Windows authentication events and endpoint activity.

### Dashboard Name

**RDP Security Monitoring Dashboard**

### Dashboard Panels

| Panel                        | Visualization | Purpose                              |
| ---------------------------- | ------------- | ------------------------------------ |
| Total Failed Logins          | Single Value  | Monitor failed authentication volume |
| Successful Logins            | Single Value  | Monitor successful authentication    |
| Failed Logins Over Time      | Line Chart    | Identify authentication spikes       |
| Top Source IPs               | Bar Chart     | Identify frequent failure sources    |
| Login Success vs Failure     | Pie Chart     | Compare authentication outcomes      |
| Recent Authentication Events | Table         | Investigate recent login activity    |

### Additional Monitoring

The dashboard can be expanded with:

- Sysmon process execution monitoring.
- Endpoint network connections.
- DNS query activity.
- Privileged logon monitoring.
- Suspicious authentication patterns.


# 10. Alert Configuration

A scheduled detection alert can be configured to identify repeated failed RDP login attempts.

### Alert Name

`Repeated Failed RDP Login Detection`

### Detection Query

```spl
index=main EventCode=4625 Logon_Type=10
| eval src=coalesce(Source_Network_Address, IpAddress)
| eval user=coalesce(Account_Name, TargetUserName)
| bin _time span=10m
| stats count as Failed_Attempts
    by _time src user
| where Failed_Attempts >= 5
```

### Alert Configuration

| Setting           | Value                                     |
| ----------------- | ----------------------------------------- |
| Alert Type        | Scheduled                                 |
| Schedule          | Every 5 minutes                           |
| Time Window       | 10 minutes                                |
| Trigger Condition | Number of results greater than 0          |
| Threshold         | 5 failed attempts                         |
| Severity          | Medium                                    |
| Action            | Configured notification or logging action |

**Validation procedure:**

1. Generate controlled failed RDP login attempts.
2. Verify Event ID 4625 in Windows Event Viewer.
3. Verify the events in Splunk.
4. Run the detection search.
5. Confirm whether the threshold is met.
6. Verify the scheduled alert triggers.


The detection scenarios are associated with the following MITRE ATT&CK techniques.

| Technique ID | Technique                                | Relevance                               |
| ------------ | ---------------------------------------- | --------------------------------------- |
| T1110.001    | Password Guessing                        | Repeated failed authentication attempts |
| T1021.001    | Remote Services: Remote Desktop Protocol | RDP access monitoring                   |

### MITRE ATT&CK References

- Password Guessing: [https://attack.mitre.org/techniques/T1110/001/](https://attack.mitre.org/techniques/T1110/001/)
- Remote Desktop Protocol: [https://attack.mitre.org/techniques/T1021/001/](https://attack.mitre.org/techniques/T1021/001/)

These mappings describe the behavior being monitored; they do not establish that a real attack occurred.


# 12. Investigation Findings

The investigation focuses on identifying and analyzing failed RDP authentication activity generated in the isolated lab.

### Investigation Workflow

1. Generate controlled authentication failures.
2. Identify Windows Security Event ID 4625.
3. Locate the corresponding events in Splunk.
4. Identify the source network address.
5. Identify the targeted user account.
6. Examine logon type and failure reason.
7. Correlate failed and successful authentication events.
8. Determine whether the activity meets the detection threshold.

### Investigation Evidence

| Evidence              | Description                          |
| --------------------- | ------------------------------------ |
| Windows Event ID 4625 | Failed authentication                |
| Source IP             | Origin of the authentication attempt |
| Target Account        | Account being accessed               |
| Logon Type 10         | RemoteInteractive authentication     |
| Event Timestamp       | Time of the activity                 |
| Splunk Search Results | Centralized investigation evidence   |

### Investigation Result

Document the actual results after completing the test:

- Number of failed authentication events: 10
- Source IP address: 192.168.56.102
- Target account: 192.168.56.104  Windows 10
- Detection threshold: 5 min
- Detection outcome: TRUE POSITIVE


# 13. Skills Demonstrated

### SIEM Administration

- Splunk Enterprise installation and configuration.
- Receiving port configuration.
- Universal Forwarder management.
- Centralized log collection.

### Windows Security Monitoring

- Windows Security auditing.
- Event ID analysis.
- Sysmon configuration.
- Authentication monitoring.

### Detection Engineering

- SPL query development.
- Failed login detection.
- Authentication event correlation.
- Threshold-based detection logic.

### SOC Operations

- Security event investigation.
- Endpoint monitoring.
- Network activity analysis.
- Dashboard development.
- Alert configuration and validation.
- MITRE ATT&CK mapping.

### Documentation and Reporting

- Technical documentation.
- Evidence collection.
- GitHub project management.
- Incident investigation reporting.

# 14. Limitations and Future Improvements

### Current Project Scope

This lab is designed for learning and demonstration in an isolated virtual environment.

Potential limitations include:

- Limited log sources compared with an enterprise SOC.
- Lab-generated events rather than production attack telemetry.
- Detection accuracy depends on available event fields.
- Scheduled alert availability depends on Splunk licensing.
- No production-grade incident response integration.

### Future Improvements

- Integrate additional Windows endpoints.
- Add Linux authentication monitoring.
- Create correlation searches for multiple detection scenarios.
- Implement additional MITRE ATT&CK use cases.
- Improve detection logic to reduce false positives.
- Add automated alert notifications.
- Integrate threat intelligence enrichment.
- Expand the dashboard with endpoint and network monitoring.
- Document incident response playbooks.

# 15. Disclaimer

This project was developed for educational and cybersecurity learning purposes within an isolated VirtualBox home lab.

All security testing and authentication simulations are performed only against systems owned by or explicitly authorized for the project.

This repository is intended to demonstrate SIEM administration, security monitoring, SPL development, detection engineering, and SOC investigation skills.

No unauthorized systems or networks are targeted.


# References and Learning Resources

- Splunk Documentation: [https://docs.splunk.com/](https://docs.splunk.com/)
- Splunk Search Reference: [https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual)
- Microsoft Sysmon: [https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- MITRE ATT&CK: [https://attack.mitre.org/](https://attack.mitre.org/)
- Windows Security Auditing: [https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-audit-logon-events](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-audit-logon-events)

---

\<p align="center">   \<strong>Built as a Practical SOC Analyst Home Lab Project\</strong>   \<br/>   \<sub>SIEM | Security Monitoring | Detection Engineering | Incident Investigation\</sub> \</p>




