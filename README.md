# Task 4: Setup and Use a Firewall on Windows

## Objective
Configure and test basic firewall rules to understand how a firewall allows or blocks network traffic.

## Tools Used
- Windows Defender Firewall with Advanced Security
- Windows PowerShell

## Steps Performed

1. Opened Windows Defender Firewall with Advanced Security using `wf.msc`.
2. Inspected the existing inbound firewall rules.
3. Created a new inbound firewall rule to block TCP traffic on port 23 (Telnet).
4. Applied the rule to Domain, Private, and Public network profiles.
5. Verified the firewall rule configuration using PowerShell.
6. Tested connectivity to port 23 using the `Test-NetConnection` command.
7. Deleted the temporary firewall rule after testing.

## PowerShell Commands Used

**To verify the firewall rule:**
```powershell
Get-NetFirewallRule -DisplayName "Block_Inbound_Telnet_Port_23" | Get-NetFirewallPortFilter
```

**To check the rule properties:**
```powershell
Get-NetFirewallRule -DisplayName "Block_Inbound_Telnet_Port_23" | Format-List DisplayName,Enabled,Direction,Action,Profile
```

**To test port 23 connectivity:**
```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 23 -InformationLevel Detailed
```

## Test Result

The connection test returned:

`TcpTestSucceeded : False`

This indicates that the connection attempt was unsuccessful. However, this result alone does not confirm that the firewall blocked the connection, as a Telnet service may not have been listening on the port.

## Screenshots

The repository includes screenshots showing:
- Existing inbound firewall rules.
- The configured rule blocking inbound TCP port 23.
- The port 23 connectivity test result.

## Conclusion

Successfully configured, verified, tested, and removed a temporary inbound firewall rule using Windows Defender Firewall. This task provided practical experience with firewall configuration, inbound traffic filtering, TCP ports, and basic network connectivity testing.
