## Supported Platforms

### Operating Systems
-   Windows Server 2016
-   Windows Server 2019
-   Windows Server 2022
-   Windows Server 2025

### Database
-   SQL Server 2016, 2017, 2019, 2022 (As supported by MIM Service)
-   Reference: [MIM Supported Platforms](https://docs.microsoft.com/en-us/microsoft-identity-manager/microsoft-identity-manager-2016-supported-platforms)

### Core Requirements
-   Microsoft Identity Manager (MIM) 2016 SP2 - 4.6.34.0 or higher
-   IIS 10.0 or higher (IIS 6.5/8.5 no longer supported)
-   .NET Framework 3.5 (for MIM Service)

## Supported Browsers

### Modern Browsers (Fully Supported)
-   **Chrome**: Version 100 or higher
-   **Microsoft Edge**: Version 100 or higher (Chromium-based)
-   **Firefox**: Version 100 or higher
-   **Safari**: Version 15 or higher

### Legacy Browsers (Not Supported)
-   Internet Explorer (all versions) - **Not supported as of version 2022.41.0**
-   Microsoft Edge Legacy (non-Chromium)
-   Opera Mini

### Mobile Browsers
-   Chrome Mobile (Android/iOS)
-   Safari Mobile (iOS)
-   Edge Mobile (Android/iOS)

## Prerequisites

### Backend Requirements
-   .NET Framework 3.5 (required for MIM Service)
-   .NET Framework 4.8 (required for Identity Director backend)
-   SQL Native Client (required for MIM Service)
-   Visual C++ Redistributable 2015-2022

### IIS Configuration
-   **IIS 10.0 or higher** (required)
    -   Application Development
        -   .NET Extensibility 3.5
        -   .NET Extensibility 4.8
        -   ASP.NET 3.5
        -   ASP.NET 4.8
        -   Application Initialization
        -   WebSocket Protocol (for real-time features)
    -   Security
        -   Windows Authentication
        -   Request Filtering
    -   Performance
        -   Dynamic Content Compression
        -   Static Content Compression
    -   Common HTTP Features
        -   Default Document
        -   Directory Browsing
        -   HTTP Errors
        -   Static Content
        -   HTTP Redirection
-   **MIM Service** (MIM 2016 SP2 - 4.6.34.0 or higher)
    -   Must be installed with MIM Admin Account
    -   Ensure MIM Service is running and accessible

### Service Account Requirements

#### On-Premise Deployment
-   **Identity Director Service Account** (for Kerberos authentication)
    -   Domain account with appropriate permissions
    -   Can reuse existing SharePoint Pool Service account if migrating from MIM Portal

### Kerberos Configuration (On-Premise Only)
    
**Service Principal Names (SPNs)**
```bash
# For Identity Director Service Account
setspn -s HTTP/<ServerFQDN> <Domain>\<IdentityDirectorServiceAccount>
setspn -s HTTP/<ServerNetBIOSName> <Domain>\<IdentityDirectorServiceAccount>

# For MIM Service Account
setspn -s FIMService/<ServerFQDN> <Domain>\<MIMServiceAccount>
setspn -s FIMService/<ServerNetBIOSName> <Domain>\<MIMServiceAccount>
```

**Delegation Configuration**
1. In Active Directory Users and Computers:
   - Identity Director Service Account → Properties → Delegation
   - Select "Trust this user for delegation to specified services only"
   - Add MIM Service Account's FIMService SPN
   
2. MIM Service Account → Properties → Delegation
   - Select "Trust this user for delegation to specified services only"
   - Add its own FIMService SPN (self-delegation)

## Step 1: IIS Configuration

### 1.1 Create Application Pool
1. Open IIS Manager
2. Right-click **Application Pools** → **Add Application Pool**
   - **Name**: `IdentityDirector`
   - **.NET CLR Version**: `.NET CLR Version v4.0.30319`
   - **Managed Pipeline Mode**: `Classic`
   - Click **OK**

### 1.2 Configure Application Pool Advanced Settings
1. Right-click the `IdentityDirector` pool → **Advanced Settings**
2. Configure the following:
   - **General**
     - **Start Mode**: `AlwaysRunning`
   - **Process Model**
     - **Identity**: Click [...] → Custom account → Enter service account:
       - Priority order: Identity Director Service Account > SharePoint Pool Account > MIM Service Account
       - Format: `DOMAIN\ServiceAccount`

### 1.3 Create Website
1. Right-click **Sites** → **Add Website**
   - **Site name**: `IdentityDirector`
   - **Application pool**: Select `IdentityDirector` (created above)
   - **Physical path**: `C:\inetpub\IdentityDirector`
     - Create this directory if it doesn't exist
   - **Binding**:
     - **Type**: `https`
     - **IP address**: `All Unassigned` or specific IP
     - **Port**: `443`
     - **Host name**: Your server FQDN (e.g., `idm.contoso.com`)
     - **SSL certificate**: Select valid SSL certificate
     - **Require Server Name Indication**: Check if using multiple SSL sites
   - Click **OK**

### 1.4 Configure Authentication
1. Select the `IdentityDirector` site in IIS Manager
2. Double-click **Authentication**
3. Configure as follows:
   - **Anonymous Authentication**: `Disabled`
   - **ASP.NET Impersonation**: `Enabled`
   - **Windows Authentication**: `Enabled`
     - Click **Advanced Settings**:
       - **Extended Protection**: `Off`
       - **Enable Kernel-mode authentication**: `Unchecked` (important for Kerberos)
   - All other authentication methods: `Disabled`
### 1.5 Configure Kerberos Authentication
1. Open `C:\Windows\system32\inetsrv\config\applicationHost.config` in a text editor as Administrator
2. Find the `<location path="IdentityDirector">` section
3. Locate the `<windowsAuthentication>` element and add `useAppPoolCredentials="true"`:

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

4. Save the file and run `iisreset` from an elevated command prompt

## Step 2: Install Identity Director Application

### 2.1 Download and Prepare
1. Download the latest Identity Director package from [Official Release Repository](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/EtfNnJCLmdtAjR2xIIElGoEBejNKxoFg-iTeF7M1DUJSZw?e=z6Ujrb)
2. Extract the ZIP file to a temporary location

### 2.2 Backup (Critical!)
⚠️ **Always create backups before installation**

### 2.3 Deploy Application Files
1. Navigate to the extracted Identity Director folder
2. Copy all contents from the `Identity Director` folder to `C:\inetpub\IdentityDirector`
   - If updating, you can overwrite existing files
   - Ensure the service account has Full Control permissions on this directory

## Step 3: Install Identity Director Workflows

⚠️ **Important**: This step must be performed on ALL MIM Service servers in your environment.

> **Note**: The Identity Director Workflows package includes MIMWAL workflows and ID Generator workflows only.

### 3.1 Download Workflow Package
1. Download the latest Identity Director Workflows package from [Workflow Repository](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/EnaMxRaCX4hLlBp1Pjqi8-4BCU84jZm37ZgpSjtV8R6rrg?e=efRyVX)
2. Extract to a temporary location (e.g., `C:\Temp\IDWorkflows`)

### 3.2 Install Workflow Assemblies
1. **Open PowerShell as Administrator** (Run as Administrator is required for GAC registration)
2. Navigate to the extracted `Identity Director Workflows` folder:
   ```powershell
   cd "C:\Temp\IDWorkflows\Identity Director Workflows"
   ```
3. Run the registration script:
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process -Force
   .\Register.ps1
   ```
4. **Verify successful installation** - You should see 5 messages stating:
   ```
   Assembly successfully added to the cache
   ```

### 3.3 Manual Installation (if script fails)
If the PowerShell script fails, manually register each assembly:

1. Locate gacutil.exe (typically in):
   - `C:\Program Files (x86)\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.8 Tools\`
   - Or: `C:\Program Files (x86)\Microsoft SDKs\Windows\v8.1A\bin\NETFX 4.5.1 Tools\`

2. Register each assembly individually:
   ```cmd
   gacutil.exe -i MicrosoftServices.IdentityManagement.WorkflowActivityLibrary.dll
   gacutil.exe -i MicrosoftServices.IdentityManagement.WorkflowActivityLibrary.UI.dll
   gacutil.exe -i Newtonsoft.Json.dll
   gacutil.exe -i uidialogsync.dll
   gacutil.exe -i identityplusidgenerator.dll
   ```

3. Each command should return: `Assembly successfully added to the cache`

### 3.4 Restart Services
1. **Restart the MIM Service on ALL servers**:
   ```powershell
   Restart-Service FIMService
   ```
2. **Restart IIS** (on Identity Director web server):
   ```cmd
   iisreset
   ```
3. **Recommended**: Restart all MIM Service servers to ensure workflows are properly loaded


## Step 4: Initial Configuration Wizard

### 4.1 Access Identity Director
1. Open a web browser (Chrome, Edge, or Firefox recommended)
2. Navigate to: `https://<YourServerFQDN>` (e.g., `https://idm.contoso.com`)
3. **Login with MIM Administrator account** (must have MIM administrative privileges)

### 4.2 Run Installation Wizard
When accessing Identity Director for the first time, you'll see the installation wizard:

1. **Step 1: Schema Installation**
   - Click the **Install** button to deploy Identity Director schema extensions
   - This process:
     - Creates required object types and attributes
   - **Duration**: Approximately 2-5 minutes

2. **Step 2: Service Restart (Critical)**
   
   After schema installation completes, you MUST restart services:
   
   a. **Restart MIM Service on ALL servers**:
   ```powershell
   # Run on EACH MIM Service server
   Restart-Service FIMService
   ```
   
   b. **Restart IIS on web server**:
   ```cmd
   iisreset
   ```
   
   c. **Wait** for services to fully initialize

3.**Step 3: Policy Installation**
   - Click the **Install** button to deploy Identity Director policy extensions
   - This process:
     - Configures default ViewConfigurations
     - Sets up navigation and UI configurations
   - **Duration**: Approximately 2-5 minutes

4.**Step 4: Language Support**
   - Click **Install** to configure localization
   - Default: English (en-US) is always installed
   - **For additional languages**:
     - Ensure MIM Service Language Packs are installed first
     - Select only the languages you need
     - Each language adds overhead to the system
   - **Duration**: 10-30 seconds per language

5. **Step 5: Verify Installation**
   - Refresh your browser (F5 or Ctrl+F5 for hard refresh)
   - You should now see the Identity Director main interface
   - The installation wizard should no longer appear

### 4.3 Post-Installation Verification
1. **Check Navigation**: Verify the main menu appears
2. **Test Search**: Try searching for a user or resource
3. **Verify Permissions**: Ensure you can view and edit resources
4. **Check Workflows**: Navigate to Administration → Workflows to verify they're loaded

## Troubleshooting Common Installation Issues

| Issue | Solution |
|-------|----------|
| **"Access Denied" during installation** | Ensure logged-in user has MIM Administrator privileges |
| **Schema installation fails** | Check MIM Service is running and accessible |
| **Workflows not appearing** | Restart all MIM Service instances; check GAC registration |
| **Kerberos authentication fails** | Verify SPNs are correct; check delegation settings |
| **Page shows "Not Supported"** | Using Internet Explorer; switch to Chrome/Edge/Firefox |

## Next Steps

- [Configuration Guide](UI-Configuration-Object) - Customize the interface
- [Quick Start Guide](Quick-Start-Guide) - Create your first form

---

## 🎉 Success!

**Identity Director is now up and running!**

If the installation wizard reappears after completion:
1. Close the browser tab
2. Open a new tab and navigate to your Identity Director URL
3. You should now see the main interface

For additional help, refer to our [Troubleshooting Guide](Troubleshooting) or contact support.

---

## Optional: Configure MIM Portal Redirect

If you're migrating from the SharePoint-based MIM Portal and want to redirect users automatically:

### Download Redirect Package
Latest redirect package: [Download Here](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/EsCnhwLfN3JAot-sAgQFVM8Blh4-r_xeuTH9fFirC640WA?e=HRYHI5)

### Installation Steps

This configuration is optional but recommended for user convenience and backward compatibility.

Since Identity Director only supports HTTPS, you can create a redirect site to automatically forward HTTP requests:

1. **Create Redirect Website in IIS**:
   - Open IIS Manager
   - Right-click **Sites** → **Add Website**
   - **Site name**: `IdentityDirectorRedirect`
   - **Physical path**: `C:\inetpub\Redirect`
   - **Binding**: HTTP, Port 80, same hostname as Identity Director
   - **Application pool**: Use the automatically created pool

2. **Deploy Redirect Files** (if using the redirect package):
   - Extract the redirect package contents to `C:\inetpub\Redirect`
   - Edit `index.html` in the redirect folder
   - Replace `IDPORTALDNS` with your Identity Director server's FQDN
   - Save and test the redirect


This ensures users accessing http://YourServer are automatically redirected to https://YourServer.
