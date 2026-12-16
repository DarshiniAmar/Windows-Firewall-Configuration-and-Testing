
# Windows Firewall Configuration and Testing

## About the Project

This project demonstrates how to create, configure, verify, and remove an inbound firewall rule using Windows Defender Firewall in Windows 11.

The practical focuses on blocking incoming TCP traffic on port 23.

## Tools Used

- Windows 11
- Windows Defender Firewall with Advanced Security
- PowerShell

## Repository Structure

```text
Windows-Firewall-Configuration/
│
├── Firewall Configuration/
│   ├── Commands.md
│   └── steps.md
│
├── Report/
│   └── report.md
│
├── Screenshots/
│   ├── 1-Windows defender Firewall.png
│   ├── 2-Inbound rules.png
│   ├── 3-Rule type.png
│   ├── 4-Protocol and ports.png
│   ├── 5-Action.png
│   ├── 6-Profile.png
│   ├── 7-Rule Name.png
│   ├── 8-telnet rule.png
│   ├── 9-Display rule.png
│   ├── Display port.png
│   └── test port.png
│
└── README.md
```

## Folder Description

### 1. Firewall Configuration

Contains the practical instructions and PowerShell commands.

- **Commands.md:** Contains all commands used during the practical.
- **steps.md:** Explains the step-by-step firewall configuration procedure.

### 2. Report

Contains the detailed practical report.

- **report.md:** Includes the objective, tools used, firewall rule configuration, procedure, results, and conclusion.

### 3. Screenshots

Contains screenshots captured during the practical.

These screenshots show:
- Opening Windows Defender Firewall.
- Viewing existing inbound rules.
- Selecting the rule type.
- Configuring TCP protocol and port 23.
- Selecting the block action.
- Choosing firewall profiles.
- Naming and creating the rule.
- Displaying and verifying the firewall rule.
- Testing the port connection.

## Result

Successfully created and verified an inbound firewall rule configured to block TCP traffic on port 23. The connection attempt was unsuccessful, and the temporary rule was removed after testing.

## Conclusion

This practical provided hands-on experience in configuring and managing Windows Firewall rules using the graphical interface and PowerShell.
