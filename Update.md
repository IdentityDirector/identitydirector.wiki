# Update

### Documentation

This is a step by step update guide.

### Step 1 (Update Identity Director Workflows)

Only necessary if the version number of Identity Director Workflows is higher than the version number displayed at the bottom of Identity Director.

Repeat this Step for all Service Servers and Instances.
Latest Install Package can be found [here](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/Enmz8JHW-VlNmeMvu3N4uNQB5CrAP6IkVpx9BUqMTduheg?e=5XfMJU).

1. Unzip latest install package
1. Go To 'Identity Director Workflows'
1. Run IdentityDirector\Register.ps1 -PortalSiteName "MIM Portal"as Administrator with the MIM Admin or MIM Service Account
1. Open a new Powershell session
1. Run MIMWAL\Register.ps1 -PortalSiteName "MIM Portal"as Administrator with the MIM Admin or MIM Service Account
1. Run MIMWAL\UpdateWorkflowXoml.ps1 -PortalSiteName "MIM Portal" as Administrator with the MIM Admin or MIM Service Account
1. Restart the server


### Step 2 (Copy Identity Director Files)

Latest Install Package can be found [here](https://selectedat.sharepoint.com/:f:/s/IdentityDirector877/Enmz8JHW-VlNmeMvu3N4uNQB5CrAP6IkVpx9BUqMTduheg?e=5XfMJU).

1. Unzip latest install package
1. Create a backup of the FIMService database
1. Create a backup of the C:\inetpub\IdentityDirector folder
1. Copy the content of 'Identity Director Website' to the website directory (C:\inetpub\IdentityDirector)


### Step 3 (Get Started With Identity Director)

Open Identity Director in the browser with the MIM Admin service account.

1. Go to Administration -> Configuration -> Install
1. Click 'Install' on step 1 to install the Identity Director schema. This takes a few minutes.
1. Installation process tells you to__restart the MIM Service and restart IIS__
    1. Restart MIM Service onALLservice machines: (Powershell) restart-service FIMService
    1. Restart IIS: (Powershell) iisreset

1. Click 'Install' on step 2 to install the Identity Director policies. This takes a few minutes.
1. Click 'Install' on step 3 to install the Identity Director localization. This takes a few seconds.
__For other languages the MIM Service LP has to be installed. Select only the languages you want to install.__
1. Click 'Continue' to customize the Identity Director portal.
__Identity Director is up and running!__


