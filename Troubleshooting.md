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

### Problem: Installation Fails at Schema Step

**Symptoms:**
- Installation hangs at Step 1
- Error: "Failed to install Identity Director schema"
- Timeout after several minutes

**Diagnosis:**
```powershell
# Check MIM Service permissions
Get-WmiObject Win32_Service -Filter "Name='FIMService'" | Select StartName

# Verify SQL permissions
sqlcmd -S localhost -d FIMService -Q "SELECT IS_ROLEMEMBER('db_owner')"
```

**Solutions:**

1. **Insufficient SQL permissions:**
   ```sql
   -- Grant permissions to MIM Service account
   USE FIMService;
   ALTER ROLE db_owner ADD MEMBER [DOMAIN\MIMService];
   GO
   ```

2. **MIM Service not running:**
   ```powershell
   Start-Service FIMService
   Restart-Service IIS
   ```

3. **Schema already partially installed:**
   ```sql
   -- Check for existing Identity Director objects
   SELECT * FROM [fim].[Objects] 
   WHERE ObjectType = 'ma-data' 
   AND DisplayName LIKE '%Identity Director%'
   
   -- Clean up if needed (BACKUP FIRST!)
   DELETE FROM [fim].[Objects] WHERE DisplayName LIKE '%Identity Director%'
   ```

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

### Problem: MSAL/Azure AD Login Fails

**Symptoms:**
- Redirect loop to Azure AD
- "AADSTS50011: Reply URL mismatch"
- Token acquisition errors

**Solutions:**

1. **Fix redirect URI mismatch:**
   ```typescript
   // Check environment.cloudprod.ts
   msalConfig: {
     auth: {
       redirectUri: 'https://your-exact-domain.com'  // Must match Azure AD exactly
     }
   }
   ```

2. **Clear browser cache:**
   ```javascript
   // In browser console
   sessionStorage.clear();
   localStorage.clear();
   // Clear cookies for login.microsoftonline.com
   ```

3. **Enable third-party cookies:**
   - Chrome: Settings → Privacy → Cookies → Allow all cookies
   - Or add exception for: `[*.]microsoftonline.com`

## Performance Issues

### Problem: Slow Page Load Times

**Symptoms:**
- Forms take >5 seconds to load
- Browser becomes unresponsive
- High memory usage

**Diagnosis:**
```typescript
// Add to main.ts for performance profiling
if (!environment.production) {
  enableDebugTools(appRef);
  window['ng'].profiler.timeChangeDetection();
}
```

**Solutions:**

1. **Enable production mode:**
   ```typescript
   // Ensure production build
   ng build --configuration=production
   
   // Check environment file
   export const environment = {
     production: true  // Must be true for production
   };
   ```

2. **Optimize change detection:**
   ```typescript
   // In components with large forms
   @Component({
     changeDetection: ChangeDetectionStrategy.OnPush
   })
   ```

3. **Implement pagination:**
   ```xml
   <!-- In DialogConfiguration XML -->
   <my:Control my:TypeName="UocListView">
     <my:Properties>
       <my:Property my:Name="PageSize" my:Value="50"/>
       <my:Property my:Name="EnablePaging" my:Value="true"/>
     </my:Properties>
   </my:Control>
   ```

### Problem: API Calls Timeout

**Symptoms:**
- "Request timeout" errors
- Operations incomplete
- Loading spinners never stop

**Solutions:**

1. **Increase timeout settings:**
   ```xml
   <!-- web.config -->
   <system.web>
     <httpRuntime executionTimeout="300" maxRequestLength="51200" />
   </system.web>
   ```

2. **Optimize database queries:**
   ```sql
   -- Add indexes for common queries
   CREATE INDEX IX_Person_AccountName 
   ON [fim].[Objects] (AccountName) 
   WHERE ObjectType = 'Person';
   ```

3. **Implement caching:**
   ```typescript
   // In cache.service.ts
   private cache = new Map<string, Observable<any>>();
   
   getData(key: string): Observable<any> {
     if (!this.cache.has(key)) {
       this.cache.set(key, this.http.get(url).pipe(
         shareReplay(1)
       ));
     }
     return this.cache.get(key);
   }
   ```

## Form and Control Issues

### Problem: Controls Not Displaying

**Symptoms:**
- Blank areas where controls should be
- "Unknown control type" errors
- Controls visible but not interactive

**Diagnosis:**
```javascript
// Browser console
console.log(window['app'].viewConfig);
// Check for null/undefined control configurations
```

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
   <my:Property my:Name="RequiredErrorMessage" 
                my:Value="This field is required"/>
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

2. **Check search permissions:**
   ```sql
   -- Verify user has read permissions
   SELECT * FROM [fim].[UserPermissions]
   WHERE PrincipalID = 'user-guid'
   AND ObjectType = 'Person'
   ```

## Browser-Specific Issues

### Problem: Works in Chrome but Not Edge

**Diagnosis:**
```javascript
// Check browser version
console.log(navigator.userAgent);
```

**Solutions:**

1. **Clear Edge cache:**
   - Settings → Privacy → Clear browsing data
   - Select: Cached images and files

2. **Disable Edge IE mode:**
   - edge://settings/defaultBrowser
   - Remove site from IE mode list

3. **Enable JavaScript:**
   - edge://settings/content/javascript
   - Ensure site is not blocked

### Problem: Console Errors

**Common errors and solutions:**

| Error | Solution |
|-------|----------|
| `Cannot read property 'X' of undefined` | Check data bindings and null checks |
| `ExpressionChangedAfterItHasBeenCheckedError` | Move logic to ngAfterViewInit |
| `NetworkError: 404 Not Found` | Verify API endpoint URLs |
| `CORS blocked` | Configure CORS in IIS |
| `Maximum call stack exceeded` | Check for circular references |

## Database Issues

### Problem: Database Connection Fails

**Symptoms:**
- "Cannot connect to database" errors
- Service won't start
- Installation fails

**Solutions:**

1. **Verify connection string:**
   ```xml
   <!-- web.config -->
   <connectionStrings>
     <add name="FIMService" 
          connectionString="Data Source=SERVER;Initial Catalog=FIMService;Integrated Security=SSPI"
          providerName="System.Data.SqlClient" />
   </connectionStrings>
   ```

2. **Test connectivity:**
   ```powershell
   # Test SQL connection
   $conn = New-Object System.Data.SqlClient.SqlConnection
   $conn.ConnectionString = "Data Source=SERVER;Initial Catalog=FIMService;Integrated Security=SSPI"
   $conn.Open()
   $conn.State  # Should show "Open"
   $conn.Close()
   ```

## Logging and Diagnostics

### Enable Detailed Logging

1. **Frontend logging:**
   ```typescript
   // In environment.ts
   export const environment = {
     logLevel: 'debug',
     enableConsoleLogging: true
   };
   ```

2. **Backend logging:**
   ```xml
   <!-- web.config -->
   <system.diagnostics>
     <trace autoflush="true">
       <listeners>
         <add name="textWriterTraceListener" 
              type="System.Diagnostics.TextWriterTraceListener" 
              initializeData="C:\Logs\IdentityDirector.log" />
       </listeners>
     </trace>
   </system.diagnostics>
   ```

3. **IIS Failed Request Tracing:**
   ```powershell
   # Enable tracing
   Enable-WebRequestTracing -Name "IdentityDirector" `
     -StatusCodes "400-999" `
     -Path "C:\inetpub\logs\FailedReqLogFiles"
   ```

### Useful Diagnostic Commands

```powershell
# Check application pool recycling
Get-EventLog -LogName System -Source WAS | Where {$_.EventID -eq 5074}

# View IIS logs
Get-Content "C:\inetpub\logs\LogFiles\W3SVC1\*.log" -Tail 50

# Check memory usage
Get-Process w3wp | Select ProcessName, @{n='Memory(MB)';e={$_.WorkingSet/1MB}}

# Test API endpoint
Invoke-RestMethod -Uri "https://localhost/api/schema/Person" -UseDefaultCredentials
```

## Getting Support

### Information to Collect

When requesting support, provide:

1. **Version information:**
   ```powershell
   # Get version
   (Get-Content "C:\inetpub\IdentityDirector\version.json" | ConvertFrom-Json).version
   ```

2. **Error details:**
   - Exact error message
   - Browser console output (F12)
   - Network tab HAR file
   - Event Viewer entries

3. **Configuration:**
   - Environment (cloud/on-premise)
   - Browser and version
   - Number of users affected

4. **Reproduction steps:**
   - Detailed steps to reproduce
   - Test data (sanitized)
   - Expected vs actual behavior

### Support Channels

- **GitHub Issues**: [Report bugs](https://github.com/IdentityDirector/identitydirector/issues)
- **Documentation**: [Wiki](https://github.com/IdentityDirector/identitydirector/wiki)
- **Community Forum**: [Discussions](https://github.com/IdentityDirector/identitydirector/discussions)
- **Commercial Support**: [Identity Director Support](https://www.identitydirector.com/support)

## Quick Fixes Reference

| Symptom | Quick Fix |
|---------|-----------|
| Blank page | Clear browser cache, check console |
| 401 error | Restart app pool, check SPNs |
| Slow forms | Reduce control count, enable paging |
| Missing data | Check permissions, verify bindings |
| Can't save | Check Required fields, validation |
| Search fails | Increase timeout, check indexes |
| Workflow errors | Restart FIM Service, check GAC |
| Memory issues | Recycle app pool, increase RAM |

## Prevention Tips

1. **Regular maintenance:**
   - Schedule app pool recycling
   - Monitor disk space
   - Update statistics on database
   - Clear old logs

2. **Performance monitoring:**
   - Set up Application Insights
   - Monitor response times
   - Track error rates
   - Watch memory usage

3. **Testing procedures:**
   - Test after updates
   - Validate configurations
   - Check different browsers
   - Load test before production