# Practical Steps

## Step 1: Open Windows Firewall
1. Press `Windows + R`.
2. Type `wf.msc`.
3. Press Enter.

## Step 2: View Existing Rules
1. Click **Inbound Rules**.
2. View the existing firewall rules.

## Step 3: Create a New Rule
1. Click **New Rule**.
2. Select **Port** and click **Next**.
3. Select **TCP**.
4. Select **Specific local ports** and enter `23`.
5. Click **Next**.
6. Select **Block the connection**.
7. Click **Next**.
8. Select **Domain**, **Private**, and **Public**.
9. Click **Next**.
10. Enter the name `Block Telnet Port 23`.
11. Click **Finish**.

## Step 4: Verify the Rule

Open PowerShell as Administrator and run:

```powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23" | Format-List DisplayName,Enabled,Direction,Action
