🛡️ Splunk SIEM Home Lab

Windows Security Monitoring & RDP Brute Force Detection

<p align="center">   <strong>A Practical Security Operations Center (SOC) Home Lab Project</strong> </p>

<p align="center">   <img src="https://img.shields.io/badge/SIEM-Splunk%20Enterprise-black?logo=splunk" />   <img src="https://img.shields.io/badge/OS-Windows10-blue" />   <img src="https://img.shields.io/badge/Endpoint-Sysmon-orange" />   <img src="https://img.shields.io/badge/Language-SPL-green" />   <img src="https://img.shields.io/badge/Virtualization-VirtualBox-blue" />   <img src="https://img.shields.io/badge/Focus-SOC%20Analyst-red" /> </p>


## Project Overview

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


## Project Objectives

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


## Lab Architecture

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


## Technologies and Tools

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


## Environment and Network Configuration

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


