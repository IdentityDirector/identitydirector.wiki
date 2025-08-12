# Installation and Deployment

This comprehensive guide covers all deployment scenarios for Identity Director, including on-premise, cloud, and hybrid installations.

## 📋 Quick Navigation

- [Prerequisites](#prerequisites)
- [On-Premise Installation](#on-premise-installation)
- [Cloud Deployment](#cloud-deployment)
- [Update Existing Installation](#update-existing-installation)
- [Troubleshooting](#troubleshooting)
- [Migration from MIM Portal](#migration-from-mim-portal)

---

## Supported Platforms

### Operating Systems
- Windows Server 2016, 2019, 2022, 2025
- Azure App Service (for cloud deployments)
- Docker/Kubernetes (containerized deployments)

### Database
- SQL Server 2016, 2017, 2019, 2022 ([MIM Support Matrix](https://docs.microsoft.com/microsoft-identity-manager/microsoft-identity-manager-2016-supported-platforms))
- Azure SQL Database (for cloud deployments)

### Core Requirements
- Microsoft Identity Manager (MIM) 2016 SP2 - 4.6.34.0 or higher
- IIS 10.0 or higher
- .NET Framework 4.8 (backend)
- Node.js 16.x or 18.x LTS (for frontend development)
- Angular 14.2.x (frontend framework)

### Supported Browsers
| Browser | Minimum Version | Status |
|---------|----------------|---------|
| Chrome | 100+ | ✅ Fully Supported |
| Edge (Chromium) | 100+ | ✅ Fully Supported |
| Firefox | 100+ | ✅ Fully Supported |
| Safari | 15+ | ✅ Fully Supported |
| Chrome Mobile | Latest | ✅ Supported |
| Safari Mobile | Latest | ✅ Supported |
| Internet Explorer | Any | ❌ Not Supported |

---

## Prerequisites

### System Requirements

#### Backend (Required)
- .NET Framework 3.5 (for MIM Service)
- .NET Framework 4.8 (for Identity Director)
- SQL Native Client
- Visual C++ Redistributable 2015-2022

#### Frontend Development (Optional)
- Node.js 16.x or 18.x LTS
- npm 8.x or higher
- Angular CLI 14.2.x (`npm install -g @angular/cli@14.2`)
- VS Code or preferred IDE

#### IIS Features
Enable the following Windows features:
```powershell
# Run as Administrator
Enable-WindowsOptionalFeature -Online -FeatureName `
    IIS-WebServerRole, `
    IIS-WebServer, `
    IIS-CommonHttpFeatures, `
    IIS-HttpErrors, `
    IIS-HttpRedirect, `
    IIS-ApplicationDevelopment, `
    IIS-NetFxExtensibility45, `
    IIS-HealthAndDiagnostics, `
    IIS-HttpLogging, `
    IIS-Security, `
    IIS-RequestFiltering, `
    IIS-WindowsAuthentication, `
    IIS-ApplicationInit, `
    IIS-NetFxExtensibility, `
    IIS-ISAPIExtensions, `
    IIS-ISAPIFilter, `
    IIS-ASPNET45, `
    IIS-WebSockets, `
    IIS-HttpCompressionStatic, `
    IIS-HttpCompressionDynamic
```

### Service Account Setup

#### On-Premise Deployment
Create a domain service account with:
- "Log on as a service" right
- Read access to MIM Service database
- Local login rights on IIS server
- Can reuse SharePoint Pool account if migrating from MIM Portal

#### Cloud Deployment (Azure AD)
Register an Azure AD application with:
- Application (client) ID
- Directory (tenant) ID  
- Client secret or certificate
- Configured redirect URIs
- API permissions for Microsoft Graph

---

## On-Premise Installation

### Step 1: Configure Kerberos (Required for SSO)

#### 1.1 Set Service Principal Names
```powershell
# Run as Domain Administrator
# Replace values with your environment details

$ServerFQDN = "idm.contoso.com"
$ServerNetBIOS = "IDM-SERVER"
$IDServiceAccount = "CONTOSO\svc-identitydirector"
$MIMServiceAccount = "CONTOSO\svc-mimservice"

# SPNs for Identity Director
setspn -s HTTP/$ServerFQDN $IDServiceAccount
setspn -s HTTP/$ServerNetBIOS $IDServiceAccount

# SPNs for MIM Service
setspn -s FIMService/$ServerFQDN $MIMServiceAccount
setspn -s FIMService/$ServerNetBIOS $MIMServiceAccount

# Verify SPNs
setspn -L $IDServiceAccount
setspn -L $MIMServiceAccount
```

#### 1.2 Configure Delegation
1. Open **Active Directory Users and Computers**
2. Enable **Advanced Features** in View menu
3. Configure Identity Director Service Account:
   - Properties → Delegation tab
   - Select "Trust this user for delegation to specified services only"
   - Use Kerberos only
   - Add → Users or Computers → Enter MIM Service Account
   - Select FIMService SPNs
4. Configure MIM Service Account (self-delegation):
   - Same steps but add its own FIMService SPNs

### Step 2: IIS Configuration

#### 2.1 Create Application Pool
```powershell
# Run in IIS Manager or PowerShell
Import-Module WebAdministration

New-WebAppPool -Name "IdentityDirector"
Set-ItemProperty -Path "IIS:\AppPools\IdentityDirector" -Name processIdentity.identityType -Value SpecificUser
Set-ItemProperty -Path "IIS:\AppPools\IdentityDirector" -Name processIdentity.userName -Value $IDServiceAccount
Set-ItemProperty -Path "IIS:\AppPools\IdentityDirector" -Name processIdentity.password -Value $Password
Set-ItemProperty -Path "IIS:\AppPools\IdentityDirector" -Name startMode -Value AlwaysRunning
Set-ItemProperty -Path "IIS:\AppPools\IdentityDirector" -Name recycling.periodicRestart.time -Value "00:00:00"
Set-ItemProperty -Path "IIS:\AppPools\IdentityDirector" -Name managedPipelineMode -Value Classic
```

#### 2.2 Create Website
```powershell
# Create website directory
New-Item -ItemType Directory -Path "C:\inetpub\IdentityDirector" -Force

# Create IIS website
New-Website -Name "IdentityDirector" `
    -Port 443 `
    -Protocol https `
    -HostHeader $ServerFQDN `
    -PhysicalPath "C:\inetpub\IdentityDirector" `
    -ApplicationPool "IdentityDirector" `
    -Ssl

# Bind SSL certificate (replace thumbprint)
$cert = Get-ChildItem -Path Cert:\LocalMachine\My | Where-Object {$_.Subject -match "CN=$ServerFQDN"}
New-WebBinding -Name "IdentityDirector" -Protocol https -Port 443 -HostHeader $ServerFQDN -SslFlags 1
(Get-WebBinding -Name "IdentityDirector" -Protocol https).AddSslCertificate($cert.Thumbprint, "My")
```

#### 2.3 Configure Authentication
```powershell
# Disable anonymous authentication
Set-WebConfigurationProperty -Filter "/system.webServer/security/authentication/anonymousAuthentication" `
    -Name enabled -Value False -PSPath "IIS:\Sites\IdentityDirector"

# Enable Windows authentication
Set-WebConfigurationProperty -Filter "/system.webServer/security/authentication/windowsAuthentication" `
    -Name enabled -Value True -PSPath "IIS:\Sites\IdentityDirector"

# Enable ASP.NET Impersonation
Set-WebConfigurationProperty -Filter "/system.web/identity" `
    -Name impersonate -Value True -PSPath "IIS:\Sites\IdentityDirector"
```

#### 2.4 Enable Kerberos
Edit `C:\Windows\system32\inetsrv\config\applicationHost.config`:
```xml
<location path="IdentityDirector">
    <system.webServer>
        <security>
            <authentication>
                <windowsAuthentication enabled="true" useAppPoolCredentials="true">
                    <providers>
                        <clear />
                        <add value="Negotiate" />
                        <add value="NTLM" />
                    </providers>
                </windowsAuthentication>
            </authentication>
        </security>
    </system.webServer>
</location>
```

### Step 3: Deploy Identity Director

#### 3.1 Backup First! ⚠️
```powershell
# Backup MIM Service database
Backup-SqlDatabase -ServerInstance "SQL-SERVER" -Database "FIMService" `
    -BackupFile "C:\Backup\FIMService_$(Get-Date -Format 'yyyyMMdd_HHmmss').bak"

# Backup IIS configuration
& $env:windir\system32\inetsrv\appcmd.exe add backup "PreIdentityDirector_$(Get-Date -Format 'yyyyMMdd')"
```

#### 3.2 Install Application
1. Download latest release: [Identity Director Package](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/EtfNnJCLmdtAjR2xIIElGoEBejNKxoFg-iTeF7M1DUJSZw)
2. Extract ZIP to temporary location
3. Copy all contents to `C:\inetpub\IdentityDirector`
4. Set permissions:
```powershell
$acl = Get-Acl "C:\inetpub\IdentityDirector"
$permission = "$IDServiceAccount","FullControl","ContainerInherit,ObjectInherit","None","Allow"
$accessRule = New-Object System.Security.AccessControl.FileSystemAccessRule $permission
$acl.SetAccessRule($accessRule)
Set-Acl "C:\inetpub\IdentityDirector" $acl
```

### Step 4: Install Workflows

⚠️ **Perform on ALL MIM Service servers**

#### 4.1 Download and Install
1. Download: [Workflow Package](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/EnaMxRaCX4hLlBp1Pjqi8-4BCU84jZm37ZgpSjtV8R6rrg)
2. Extract to `C:\Temp\IDWorkflows`
3. Run PowerShell as Administrator:
```powershell
cd "C:\Temp\IDWorkflows\Identity Director Workflows"
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process -Force
.\Register.ps1

# Verify: Should see 5x "Assembly successfully added to the cache"
```

#### 4.2 Restart Services
```powershell
# On ALL MIM Service servers
Restart-Service FIMService -Force

# On IIS server
iisreset /restart

# Wait 2-3 minutes for initialization
Start-Sleep -Seconds 180
```

### Step 5: Run Configuration Wizard

1. Open browser and navigate to `https://your-server-fqdn`
2. Login with MIM Administrator account
3. Follow the Installation Wizard:
   - **Step 1**: Install Schema (2-5 minutes)
   - **Step 2**: Restart services (critical!)
   - **Step 3**: Install Security Policies
   - **Step 4**: Configure Localization
4. Click **Finish** when complete

---

## Cloud Deployment

### Azure App Service Deployment

#### 1. Prepare Azure Resources
```powershell
# Azure CLI commands
$ResourceGroup = "rg-identitydirector"
$AppServicePlan = "asp-identitydirector"
$WebAppName = "app-identitydirector"
$Location = "eastus"

# Create resource group
az group create --name $ResourceGroup --location $Location

# Create App Service Plan
az appservice plan create --name $AppServicePlan --resource-group $ResourceGroup --sku B2 --is-linux

# Create Web App
az webapp create --name $WebAppName --resource-group $ResourceGroup --plan $AppServicePlan --runtime "NODE|18-lts"
```

#### 2. Configure Azure AD Authentication
```powershell
# Register application in Azure AD
$AppRegistration = az ad app create --display-name "Identity Director" `
    --sign-in-audience AzureADMyOrg `
    --web-redirect-uris "https://$WebAppName.azurewebsites.net/auth/callback"

# Create client secret
$ClientSecret = az ad app credential reset --id $AppRegistration.appId
```

#### 3. Deploy Application
```powershell
# Build frontend
cd frontend
npm install
npm run build:cloudprod

# Deploy to Azure
az webapp deployment source config-zip --resource-group $ResourceGroup `
    --name $WebAppName --src deployment.zip
```

#### 4. Configure Environment Variables
```powershell
az webapp config appsettings set --resource-group $ResourceGroup --name $WebAppName --settings `
    MYENV_Type=cloud `
    AZURE_CLIENT_ID=$AppRegistration.appId `
    AZURE_TENANT_ID=$TenantId `
    AZURE_CLIENT_SECRET=$ClientSecret.password `
    MIM_SERVICE_URL=https://mim-api.contoso.com
```

---

## Update Existing Installation

### Before You Update
1. **Check current version**: Settings → About
2. **Review changelog**: [Release Notes](Changelog)
3. **Create backups**: Database and IIS configuration
4. **Test in non-production** environment first

### Update Process
1. Download latest release package
2. Stop IIS: `iisreset /stop`
3. Backup current installation: `xcopy C:\inetpub\IdentityDirector C:\Backup\IdentityDirector_backup /E /I`
4. Extract and copy new files (overwrite existing)
5. If workflows updated:
   - Re-run workflow registration script
   - Restart MIM Service on all servers
6. Start IIS: `iisreset /start`
7. Clear browser cache and test

### Version-Specific Updates
- **From < 2022.41.0**: Remove Internet Explorer support, update browsers
- **From < 2023.1.0**: Update to Angular 14, rebuild frontend
- **From < 2024.1.0**: Enable MSAL authentication for cloud

---

## Troubleshooting

### Common Issues and Solutions

| Issue | Symptoms | Solution |
|-------|----------|----------|
| **Kerberos Authentication Failure** | Login prompts repeatedly, 401 errors | Verify SPNs, check delegation, ensure time sync |
| **Schema Installation Fails** | Error during wizard step 1 | Check MIM Service running, SQL permissions, network connectivity |
| **Workflows Not Loading** | Actions don't execute, missing in UI | Re-register GAC assemblies, restart all MIM services |
| **"Not Supported" Message** | Page shows browser error | Using Internet Explorer; switch to Chrome/Edge/Firefox |
| **Performance Issues** | Slow page loads, timeouts | Check SQL indexes, enable IIS compression, review app pool settings |
| **MSAL Authentication Issues** | Can't login in cloud mode | Verify Azure AD app registration, check redirect URIs |

### Diagnostic Commands
```powershell
# Check service status
Get-Service FIMService, W3SVC | Format-Table Name, Status, StartType

# Verify SPNs
setspn -Q HTTP/your-server-fqdn

# Test Kerberos
klist tickets

# Check GAC registration
gacutil -l | findstr "IdentityManagement"

# IIS application pool status
Get-WebAppPoolState -Name IdentityDirector

# View recent errors
Get-EventLog -LogName Application -Source "Identity Director" -Newest 20
```

### Log File Locations
- IIS Logs: `C:\inetpub\logs\LogFiles\W3SVC*`
- Identity Director: `C:\inetpub\IdentityDirector\logs`
- MIM Service: Windows Event Log → Applications and Services → Forefront Identity Manager
- Browser Console: F12 → Console tab

---

## Migration from MIM Portal

See detailed guide: [Migration from MIM Portal](Migration-From-MIM-Portal)

### Quick Migration Steps
1. Export existing RCDCs from MIM Portal
2. Convert RCDCs to DialogConfigurations using migration tool
3. Install Identity Director alongside MIM Portal
4. Test with pilot users
5. Redirect MIM Portal URLs to Identity Director
6. Decommission SharePoint when ready

---

## Security Hardening

### Recommended Security Settings
```xml
<!-- web.config security headers -->
<system.webServer>
  <httpProtocol>
    <customHeaders>
      <add name="X-Frame-Options" value="SAMEORIGIN" />
      <add name="X-Content-Type-Options" value="nosniff" />
      <add name="X-XSS-Protection" value="1; mode=block" />
      <add name="Strict-Transport-Security" value="max-age=31536000; includeSubDomains" />
      <add name="Content-Security-Policy" value="default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';" />
    </customHeaders>
  </httpProtocol>
</system.webServer>
```

### SSL/TLS Configuration
- Use TLS 1.2 or higher only
- Disable SSL 2.0/3.0 and TLS 1.0/1.1
- Use strong cipher suites
- Implement HSTS headers

---

## Next Steps

- 📚 [Quick Start Guide](Quick-Start-Guide) - Create your first form
- 🎨 [UI Configuration](UI-Configuration-Object) - Customize the interface
- 🔧 [Dialog Configuration Language](Dialog-Configuration-Language) - Build dynamic forms
- 🚀 [Advanced Patterns](Advanced-Patterns) - Complex implementations
- 📊 [Frontend Architecture](Frontend-Architecture) - Technical deep dive

---

## Support

- **Documentation**: [Identity Director Wiki](https://github.com/IdentityDirector/identitydirector/wiki)
- **Issues**: [GitHub Issues](https://github.com/IdentityDirector/identitydirector/issues)
- **Downloads**: [Latest Releases](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/Enmz8JHW-VlNmeMvu3N4uNQB5CrAP6IkVpx9BUqMTduheg)
- **Commercial Support**: [Identity Director Website](https://www.identitydirector.com/)