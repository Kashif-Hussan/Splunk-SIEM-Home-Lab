🛡️ Splunk SIEM Home Lab

Windows Security Monitoring & RDP Brute Force Detection

<p align="center">   <strong>A Practical Security Operations Center (SOC) Home Lab Project</strong> </p>

<p align="center">   <img src="https://img.shields.io/badge/SIEM-Splunk%20Enterprise-black?logo=splunk" />   <img src="https://img.shields.io/badge/OS-Windows10-blue" />   <img src="https://img.shields.io/badge/Endpoint-Sysmon-orange" />   <img src="https://img.shields.io/badge/Language-SPL-green" />   <img src="https://img.shields.io/badge/Virtualization-VirtualBox-blue" />   <img src="https://img.shields.io/badge/Focus-SOC%20Analyst-red" /> </p>


## Project Overview

This project demonstrates the deployment and configuration of a Security Information and Event Management (SIEM) solution using Splunk Enterprise in an isolated VirtualBox home lab.

The primary objective is to simulate a real-world SOC monitoring environment in which security logs are collected, centralized, analyzed, and investigated to identify suspicious activities.

The lab uses Windows Server 2022 as the monitored endpoint, Sysmon for enhanced endpoint visibility, and Splunk Universal Forwarder for log collection and forwarding to Splunk Enterprise.

The main detection use case focuses on identifying repeated failed Remote Desktop Protocol (RDP) authentication attempts using Windows Security Event ID 4625.

The project demonstrates an end-to-end security monitoring workflow:

SIEM deployment and configuration.

Centralized Windows log collection.

Endpoint monitoring using Sysmon.

SPL-based security event analysis.

RDP brute-force detection.

SOC dashboard development.

Security alert configuration and validation.

Incident investigation and documentation.

Project Type: Cybersecurity / SOC Home Lab
Primary Focus: SIEM Operations and Detection Engineering
Environment: Isolated VirtualBox Network


## Project Objectives

The main objectives of this project are:

Deploy Splunk Enterprise as a centralized SIEM platform.

Configure Splunk Universal Forwarder to transmit Windows logs.

Enable Windows Security auditing for authentication monitoring.

Install Sysmon to capture endpoint process and network telemetry.

Collect and analyze Windows Security and Sysmon events.

Develop SPL queries to investigate suspicious activities.

Detect repeated failed RDP authentication attempts.

Build a security monitoring dashboard.

Configure alerts for suspicious authentication activity.

Document findings using SOC investigation practices.
