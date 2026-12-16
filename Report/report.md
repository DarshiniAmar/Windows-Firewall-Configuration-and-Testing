
# Windows Firewall Configuration and Testing

## 1. Objective

To create and configure an inbound firewall rule to block incoming TCP traffic on port 23 using Windows Defender Firewall and verify the configuration.

## 2. Tools Used

- Windows 11
- Windows Defender Firewall with Advanced Security
- PowerShell

## 3. Firewall Rule Configuration

The following inbound firewall rule was created:

| Setting | Value |
|---|---|
| Rule Name | Block Telnet Port 23 |
| Rule Type | Port |
| Protocol | TCP |
| Local Port | 23 |
| Action | Block the connection |
| Profiles | Domain, Private, Public |
| Direction | Inbound |

## 4. Procedure

### Step 1: Open Windows Firewall

Opened Windows Defender Firewall with Advanced Security using `wf.msc`.

### Step 2: View Existing Rules

Selected **Inbound Rules** and viewed the existing firewall rules.

### Step 3: Create a Firewall Rule

Created a new inbound rule with TCP protocol, local port 23, and the action set to **Block the connection**. Applied the rule to Domain, Private, and Public profiles.

### Step 4: Verify the Firewall Rule

Used PowerShell to verify the created firewall rule.

**Verification Results:**

- Enabled: True
- Direction: Inbound
- Action: Block

### Step 5: Test the Connection

Executed the following command:

```powershell
Test-NetConnection 127.0.0.1 -Port 23
```

**Result:**

```text
TcpTestSucceeded : False
```

The connection attempt was unsuccessful. This result alone does not confirm that the firewall caused the failure.

### Step 6: Remove the Firewall Rule

Removed the temporary firewall rule using PowerShell and verified its removal.

No matching rule was returned.

## 5. Result

Successfully created and verified an inbound firewall rule configured to block TCP traffic on port 23. The connection attempt was unsuccessful, and the temporary rule was removed after testing.

## 6. Conclusion

This practical demonstrated how to create, configure, verify, test, and remove an inbound firewall rule using Windows Defender Firewall and PowerShell.
