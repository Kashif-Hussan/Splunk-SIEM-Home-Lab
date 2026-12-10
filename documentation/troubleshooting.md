# Troubleshooting Guide

## Issue 1: Forwarder Not Connecting

Checks:
- Verify the Universal Forwarder service.
- Verify the Splunk receiving port.
- Check network connectivity.
- Review forwarder logs.

## Issue 2: No Events in Splunk

Checks:
- Verify the configured index.
- Verify inputs.conf.
- Check audit policy.
- Verify Sysmon event generation.
- Review the search time range.

## Issue 3: RDP Connection Failure

Checks:
- Verify Remote Desktop is enabled.
- Verify the RDP service.
- Check TCP port 3389.
- Review Windows firewall settings.
