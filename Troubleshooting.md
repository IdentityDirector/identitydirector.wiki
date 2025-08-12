# Troubleshooting Guide

This comprehensive guide helps diagnose and resolve common issues with Identity Director. Use the quick navigation below to jump to your specific problem area.

## Quick Diagnostic Checklist

Before diving into specific issues, run through this checklist:

```powershell
# 1. Check IIS Application Pool is running
Get-WebAppPoolState -Name "IdentityDirector"

# 2. Verify MIM Service is running
Get-Service FIMService

# 3. Test database connectivity
Test-NetConnection -ComputerName "sql-server" -Port 1433

# 4. Check Event Viewer for errors
Get-EventLog -LogName Application -Source "FIMService" -Newest 10

# 5. Verify permissions
icacls "C:\inetpub\IdentityDirector"
```

## Installation Issues

### Problem: Workflows Not Registering

**Symptoms:**
- Register.ps1 fails
- "Assembly not found" errors
- Workflows not appearing in MIM

**Solutions:**

1. **Run as Administrator:**
   ```powershell
   # Right-click PowerShell and "Run as Administrator"
   Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
   .\Register.ps1
   ```

2. **Manual GAC registration:**
   ```powershell
   # Find gacutil
   $gacutil = "${env:ProgramFiles(x86)}\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.8 Tools\gacutil.exe"
   
   # Register each DLL
   & $gacutil /i "MicrosoftServices.IdentityManagement.WorkflowActivityLibrary.dll"
   & $gacutil /i "Newtonsoft.Json.dll"
   ```

3. **Verify registration:**
   ```powershell
   # Check if assemblies are in GAC
   [System.Reflection.Assembly]::Load("MicrosoftServices.IdentityManagement.WorkflowActivityLibrary")
   ```

## Authentication Issues

### Problem: Windows Authentication Not Working

**Symptoms:**
- Prompted for credentials repeatedly
- 401 Unauthorized errors
- "Access Denied" messages

**Diagnosis:**
```powershell
# Check SPNs
setspn -L DOMAIN\IdentityDirectorAccount

# Verify delegation
Get-ADUser IdentityDirectorAccount -Properties msDS-AllowedToDelegateTo

# Test Kerberos
klist tickets
```

**Solutions:**

1. **Configure SPNs correctly:**
   ```powershell
   # Remove duplicate SPNs
   setspn -D HTTP/server.domain.com DOMAIN\WrongAccount
   
   # Add correct SPNs
   setspn -S HTTP/server.domain.com DOMAIN\IdentityDirectorAccount
   setspn -S HTTP/server DOMAIN\IdentityDirectorAccount
   ```

2. **Enable delegation:**
   ```powershell
   # In Active Directory Users and Computers
   # 1. Find Identity Director service account
   # 2. Properties → Delegation tab
   # 3. "Trust this user for delegation to specified services only"
   # 4. Add FIMService/servername
   ```

3. **Fix applicationHost.config:**
   ```xml
   <!-- C:\Windows\System32\inetsrv\config\applicationHost.config -->
   <location path="IdentityDirector">
     <system.webServer>
       <security>
         <authentication>
           <windowsAuthentication enabled="true" useAppPoolCredentials="true" />
         </authentication>
       </security>
     </system.webServer>
   </location>
   ```
## Form and Control Issues

### Problem: Controls Not Displaying

**Symptoms:**
- Blank areas where controls should be
- "Unknown control type" errors
- Controls visible but not interactive


**Solutions:**

1. **Fix XML syntax errors:**
   ```xml
   <!-- Common mistakes -->
   <!-- Wrong: -->
   <my:Control my:TypeName="UocTextbox">  <!-- Case sensitive! -->
   
   <!-- Correct: -->
   <my:Control my:TypeName="UocTextBox">
   ```

2. **Add missing RightsLevel:**
   ```xml
   <my:Control my:TypeName="UocTextBox"
               my:RightsLevel="{Binding Source=rights, Path=DisplayName}">
     <!-- Without RightsLevel, control assumes no permissions -->
   </my:Control>
   ```

3. **Fix binding paths:**
   ```xml
   <!-- Check attribute exists in schema -->
   <my:Property my:Name="Source" 
                my:Value="{Binding Source=object, Path=ExistingAttribute}"/>
   ```

### Problem: Validation Not Working

**Symptoms:**
- Can submit invalid data
- Error messages not showing
- Required fields can be empty

**Solutions:**

1. **Fix validation syntax:**
   ```xml
   <my:Property my:Name="Required" my:Value="true"/>  <!-- Not "True" or "TRUE" -->
   <my:Property my:Name="RegularExpression" 
                my:Value="^[a-zA-Z]+$"/>  <!-- Escape special characters -->
   ```

2. **Add validation messages:**
   ```xml
   <my:Property my:Name="RegularExpressionErrorMessage" 
                my:Value="Only letters allowed"/>
   ```

### Problem: Identity Picker Not Finding Users

**Symptoms:**
- No search results
- "No items found" message
- Timeout during search

**Solutions:**

1. **Configure search attributes:**
   ```xml
   <my:Control my:TypeName="UocIdentityPicker">
     <my:Properties>
       <my:Property my:Name="AttributesToSearch" 
                    my:Value="DisplayName;AccountName;Email"/>
       <my:Property my:Name="UsageKeywords" 
                    my:Value="Person"/>  <!-- Specify object type -->
       <my:Property my:Name="ResultLimit" 
                    my:Value="100"/>
     </my:Properties>
   </my:Control>
   ```

## Quick Fixes Reference

| Symptom | Quick Fix |
|---------|-----------|
| Blank page | Clear browser cache, check console |
| 401 error | Restart app pool, check SPNs |
| Missing data | Check permissions, verify bindings |
| Can't save | Check Required fields, validation |
| Workflow errors | Restart FIM Service, check GAC |

## Prevention Tips

1. **Regular db maintenance:**
   - Monitor disk space
   - Update statistics on database
   - Clear old logs
