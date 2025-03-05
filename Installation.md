## Supported Platforms

-   Windows Server 2012
-   Windows Server 2012 R2
-   Windows Server 2016
-   Windows Server 2019
-   Windows Server 2022
-   Windows Server 2025
-   SQL Server (As supported by MIM Service) [https://docs.microsoft.com/en-us/microsoft-identity-manager/microsoft-identity-manager-2016-supported-platforms](https://docs.microsoft.com/en-us/microsoft-identity-manager/microsoft-identity-manager-2016-supported-platforms)
-   Microsoft Identity Manager (MIM 2016 SP2 or higher)
-   IIS 6.5
-   IIS 8.5
-   IIS 10 or higher

## Supported Browsers

As of version 2022.41.0 Identity Director no longer supports IE9, IE10, IE11 and IE Mobile.

## Prerequisites

-   .NET 3.5 (needed for MIM Service)
-   SQL Native Client (needed for MIM Service)
-   IIS 10
    -   Application Development (All without CGI)
        -   .NET 3.5
        -   .NET 4.8
        -   Application Initialization
    -   Security -> Windows Authentication
-   IIS <=8.5 (Additional Settings)
    -   Add MIME Type .woff2 font/woff2
-   MIM Service  (MIM 2016 SP2 or higher) (Installed with MIM Admin Service Account)
-   Identity Director Service Account Configuration (needed for Kerberos authentication)
If MIM Portal is already installed this can be the Sharepoint Pool Service account
    -   SPN: setspn -s HTTP/_ServernameOrDNS_  _Domain_\_AccountNameIdentityDirectorServiceAccount_
    -   SPN: setspn -s FIMService/_ServernameOrDNS_  _Domain_\_AccountNameMIMServiceAccount_
    -   Delegation: Identity Director Service Account -> MIM Service Account
    -   Delegation: MIM Service Account -> MIM Service Account

## Step 1 (IIS Setup)

1.  Create App Pool
    1.  Name: IdentityDirector
    2.  Framework Version: v4 or higher
    3.  Managed Pipeline Mode: Classic
2.  Advanced App Pool Settings
    1.  Start Mode: Always Running
    2.  Identity: Identity Director Service Account or SharepointPoolAccount or MIM Service Account (in this order) type it with Domain
3.  Remove default website (Not mandatory, but recommended. At least there should be no existing bindings to Port 80 or 443)
4.  Add new website
    1.  Name: IdentityDirector
    2.  AppPool: Use the previously created app pool
    3.  Physical Path: C:\inetpub\IdentityDirector (create if not exists)
    4.  Binding: https (Identity Director does not work with http)
    5.  Hostname: Hostname or DNS (Only A-Records are working with this Kerberos Config)
    6.  SSL Certificate: Use a SSL certificate
5.  Authentication
    1.  Disable Anonymous Authentication
    2.  Enable ASP.NET Impersonation
    3.  Enable Windows Authentication
7.  Update C:\Windows\system32\inetsrv\config\applicationHost.config
    1.  add useAppPoolCredentials="true" to windowsAuthentication section in location path "Identity Director"
![image](https://github.com/user-attachments/assets/040857e4-3d05-48c1-ac1f-d94246510fd9)

## Step 2 (Identity Director)

Latest Install Package can be found [here](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/EtfNnJCLmdtAjR2xIIElGoEBejNKxoFg-iTeF7M1DUJSZw?e=z6Ujrb).

1.  Unzip latest install package
2.  **Create a backup of the FIMService database**
3.  Copy the root content of 'Identity Director' to the website directory (C:\inetpub\IdentityDirector)
All existing files can be overwritten.

## Step 3 (Install Identity Director Workflows)

**Repeat this Step for all Service Servers and Instances.**

Latest Install Package can be found [here](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/EnaMxRaCX4hLlBp1Pjqi8-4BCU84jZm37ZgpSjtV8R6rrg?e=efRyVX).

1.  Unzip latest install package
2.  Open a new Powershell session as Local Server Administrator
3.  Go To 'Identity Director Workflows'
4.  Run  Register.ps1 as Local Server Administrator
5.  Check the result for the message "**Assembly successfully added to the cache**" which should appear 5 times!
6.  If the Register.ps1 scripts do not work, register the following dll's with gacutil  _gacutil.exe -i dllname_  (Return has to be: Successfully registered, if not run it with the gacutil which is installed on the server)
    -   MicrosoftServices.IdentityManagement.WorkflowActivityLibrary.dll
    -   MicrosoftServices.IdentityManagement.WorkflowActivityLibrary.UI.dll
    -   Newtonsoft.Json.dll
    -   uidialogsync.dll
    -   identityplusidgenerator.dll
7.  Restart the server


## Step 4 (Installation)


Open Identity Director in the browser with the MIM Admin service account.

1.  Click 'Install' on step 1 to install the Identity Director schema. This takes a few minutes.
2.  Installation process tells you to **restart the MIM Service and restart IIS**
    1.  Restart MIM Service on **ALL** service machines: (Powershell) restart-service FIMService
    2.  Restart IIS: (Powershell) iisreset
3.  Click 'Install' on step 2 to install the Identity Director policies. This takes a few minutes.
4.  Click 'Install' on step 3 to install the Identity Director localization. This takes a few seconds.  
    **For other languages the MIM Service LP has to be installed. Select only the languages you want to install.**
5.  Click 'Continue' to customize the Identity Director portal. If the installation page does show up - close the tab and open the Identiy Director in a new tab.

**Identity Director is up and running!**

## Step 5 (Identity Director Redirect)

Latest Install Package can be found [here](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/EsCnhwLfN3JAot-sAgQFVM8Blh4-r_xeuTH9fFirC640WA?e=HRYHI5).

This is not mandatory.
The Identity Director portal is only available via https. To redirect users to the https site a seperate redirect site is necessary. Create a new IIS website named 'Redirect' and use the automatically created Application pool. Use 'C:\inetpub\Redirect' as physical path.

Copy the content of the Redirect package to the Redirect folder and change IDPORTALDNS in the index.html to the DNS name of the Identity Director site.
