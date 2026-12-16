
# Commands Used

## 1. Open Windows Firewall

```text
wf.msc
```

## 2. Verify the Firewall Rule

```powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23" | Format-List DisplayName,Enabled,Direction,Action
```

## 3. Test the Connection

```powershell
Test-NetConnection 127.0.0.1 -Port 23
```

**Output:**

```text
TcpTestSucceeded : False
```

## 4. Remove the Firewall Rule

```powershell
Remove-NetFirewallRule -DisplayName "Block Telnet Port 23"
```

## 5. Verify Rule Removal

```powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23"
```

**Output:** No matching rule was returned.

## Conclusion

The commands were used to open Windows Firewall, verify the firewall rule, test the connection, and remove the temporary rule.
