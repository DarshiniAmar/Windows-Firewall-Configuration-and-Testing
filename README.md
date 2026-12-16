# Windows Firewall Configuration and Testing

## Objective

To create and test a firewall rule to block incoming TCP traffic on port 23.

## Tools Used

- Windows 11
- Windows Defender Firewall
- PowerShell

## Procedure

### Step 1: Open Windows Firewall

Opened Windows Defender Firewall with Advanced Security using `wf.msc`.

### Step 2: View Existing Rules

Selected Inbound Rules and viewed the existing firewall rules.

### Step 3: Create a Firewall Rule

Created a new inbound rule with the following settings:

| Setting | Value |
| --- | --- |
| Rule Name | Block Telnet Port 23 |
| Rule Type | Port |
| Protocol | TCP |
| Local Port | 23 |
| Action | Block the connection |
| Profiles | Domain, Private, Public |

### Step 4: Verify the Rule

Used PowerShell to check the firewall rule.

Command:

```powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23" | Format-List DisplayName,Enabled,Direction,Action
```

Result:

- Enabled: True
- Direction: Inbound
- Action: Block

### Step 5: Test the Connection

Executed:

```powershell
Test-NetConnection 127.0.0.1 -Port 23
```

Result:

```text
TcpTestSucceeded : False
```

The connection was unsuccessful.

### Step 6: Remove the Firewall Rule

Removed the temporary rule using:

```powershell
Remove-NetFirewallRule -DisplayName "Block Telnet Port 23"
```

Verified its removal using:

```powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23"
```

No matching rule was returned.

## Conclusion

Successfully created and verified an inbound firewall rule to block TCP traffic on port 23. Tested the connection and removed the temporary rule after completing the practical.
