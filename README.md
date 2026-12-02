# Splunk-SOC-Home-Lab

## Project Overview

This is my first hands-on SIEM home lab project. My goal was to gain practical experience in security monitoring, threat detection, log analysis, and incident investigation using Splunk.

## Tools and Technologies

- Splunk Enterprise
- Splunk Universal Forwarder
- Windows 11
- Ubuntu Server
- Oracle VirtualBox
- Sysmon
- PowerShell
- Splunk Search Processing Language (SPL)

## Project Objectives

- Configure a Splunk SIEM environment.
- Collect and analyze Windows security logs.
- Monitor PowerShell execution.
- Detect encoded PowerShell commands.
- Configure automated security alerts.
- Perform a basic incident investigation.
- Build a SOC security monitoring dashboard.

## Incident Investigation

I simulated encoded PowerShell activity and investigated the event using Splunk. I reviewed process information, identified the user account and privilege level, and decoded a Base64 command.

The activity was confirmed to be an authorized security simulation.

## Challenges and Lessons Learned

During this project, I encountered issues with timestamp synchronization and duplicate event records. I corrected the time synchronization issue and learned how to filter duplicate results using SPL.

The underlying cause of duplicate log ingestion remains unresolved.

## Project Status
Completed – November 2026

## Project Documentation

- [Incident Investigation Report](Reports/)
- [Splunk Search Queries](SPL%20Queries/Splunk_Queries.txt)
- [Splunk Cheat Sheet](SPL%20Queries/Splunk_Cheat_Sheet.txt)
- [Project Screenshots](Screenshots/)

## SOC Security Monitoring Dashboard

Below is the dashboard I created to monitor Windows security events, PowerShell activity, and potentially suspicious encoded commands.

![SOC Security Monitoring Dashboard](Screenshots/04-SOC-Dashboard.png)

## Future Projects

- Failed login and brute-force detection
- Windows security event analysis
- Network traffic monitoring
- Additional threat detection and incident response simulations
