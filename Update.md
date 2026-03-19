## Step 1: Install Identity Director Workflows

⚠️ **Important**: This step must be performed on ALL MIM Service servers in your environment.

> **Note**: The Identity Director Workflows package includes MIMWAL workflows and ID Generator workflows only.

### 1.1 Download Workflow Package
1. Download the latest Identity Director Workflows package from [Workflow Repository](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/EnaMxRaCX4hLlBp1Pjqi8-4BCU84jZm37ZgpSjtV8R6rrg?e=efRyVX)
2. Extract to a temporary location (e.g., `C:\Temp\IDWorkflows`)

### 1.2 Install Workflow Assemblies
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
4. **Verify successful installation** - You should see 4 messages stating:
   ```
   Assembly successfully added to the cache
   ```

### 1.3 Manual Installation (if script fails)
If the PowerShell script fails, manually register each assembly:

1. Locate gacutil.exe (typically in):
   - `C:\Program Files (x86)\Microsoft SDKs\Windows\v10.0A\bin\NETFX 4.8 Tools\`
   - Or: `C:\Program Files (x86)\Microsoft SDKs\Windows\v8.1A\bin\NETFX 4.5.1 Tools\`

2. Register each assembly individually:
   ```cmd
   gacutil.exe -i MicrosoftServices.IdentityManagement.WorkflowActivityLibrary.dll
   gacutil.exe -i MicrosoftServices.IdentityManagement.WorkflowActivityLibrary.UI.dll
   gacutil.exe -i Newtonsoft.Json.dll
   gacutil.exe -i identityplusidgenerator.dll
   ```

3. Each command should return: `Assembly successfully added to the cache`

### 1.4 Update MIMWAL Workflows
 Open a new powershell window as administrator. Run the update workflow script:
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process -Force
   .\UpdateWorkflowXoml.ps1 
   ```
### 1.5 Restart Services
1. **Restart the MIM Service on ALL servers**:
   ```powershell
   Restart-Service FIMService
   ```
2. **Restart IIS** (on Identity Director web server):
   ```cmd
   iisreset
   ```
3. **Recommended**: Restart all MIM Service servers to ensure workflows are properly loaded

### Step 2 (Copy Identity Director Files)

Latest Install Package can be found [here](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/Enmz8JHW-VlNmeMvu3N4uNQB5CrAP6IkVpx9BUqMTduheg?e=5XfMJU).

1. Unzip latest install package
2. Create a backup of the FIMService database
3. Create a backup of the C:\inetpub\IdentityDirector folder
4. Delete all files in C:\inetpub\IdentityDirector
5. Copy the content of 'Identity Director' to the website directory (C:\inetpub\IdentityDirector)


### Step 3 (Get Started With Identity Director)

Open Identity Director in the browser with the MIM Admin service account. If it does show a 401 error change the url - replace 401 with install and confirm with enter. After that the install page appears - so you can continue with step 2.

1. Go to Administration -> Configuration -> Install Identity Director
1. Click 'Install' on step 1 to install the Identity Director schema. This takes a few minutes.
1. Installation process tells you to **restart the MIM Service and restart IIS**
    1. Restart MIM Service on **ALL** service machines: (Powershell) restart-service FIMService
    1. Restart IIS: (Powershell) iisreset

1. Click 'Install' on step 2 to install the Identity Director policies. This takes a few minutes.
1. Click 'Install' on step 3 to install the Identity Director localization. This takes a few seconds.
**For other languages the MIM Service LP has to be installed. Select only the languages you want in the MIM Service LP install wizard.**
1. ⚠️ Step 4 Default Config is NOT necessary when updating Identity Director. This is not necessary and will overwrite your installation.
1. Click 'Continue' to customize the Identity Director portal.

**Identity Director is up and running!**