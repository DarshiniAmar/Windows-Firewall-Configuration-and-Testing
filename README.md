

# Windows Firewall Configuration and Testing

> A beginner-level cybersecurity practical using Windows Defender Firewall and PowerShell.

## Project Overview

| Details | Description |
|---|---|
| Objective | Block incoming TCP traffic on port 23 |
| Operating System | Windows 11 |
| Firewall | Windows Defender Firewall |
| Protocol | TCP |
| Port | 23 |
| Action | Block the connection |
| Verification | PowerShell |
| Testing | Test-NetConnection |

## What I Did

- Opened Windows Defender Firewall.
- Viewed existing inbound firewall rules.
- Created a new inbound rule for TCP port 23.
- Configured the rule to block the connection.
- Verified the firewall rule using PowerShell.
- Tested the connection to port 23.
- Removed the temporary firewall rule after testing.

## Repository Structure

| Folder / File | Contents |
|---|---|
| `Firewall Configuration/` | Commands and step-by-step instructions |
| `Report/` | Practical report |
| `Screenshots/` | Screenshots of the configuration and testing process |
| `README.md` | Project overview |

## Result

Created and verified the inbound firewall rule. The connection test returned `TcpTestSucceeded : False`. The temporary rule was removed after testing.

## Tools Used

- Windows 11
- Windows Defender Firewall
- PowerShell
