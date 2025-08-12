# Cloud Deployment Guide

Identity Director supports cloud deployment with Azure Active Directory (Azure AD) authentication using Microsoft Authentication Library (MSAL). This guide covers the complete setup process for deploying Identity Director in Azure cloud environments.

## Prerequisites

### Azure Requirements
- Azure subscription with appropriate permissions
- Azure AD tenant (or Azure AD B2C tenant)
- Azure App Service or VM for hosting
- Azure SQL Database (or SQL Managed Instance)
- SSL certificate for HTTPS

### Technical Requirements
- Identity Director 2023.x or higher
- MIM Service 2016 SP2 or higher
- .NET Framework 4.8 or .NET 6+
- Node.js 16+ and npm 8+ (for building frontend)
- Angular CLI 14.2+

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   Azure AD / B2C                     │
│                  (Authentication)                    │
└─────────────────┬───────────────────────────────────┘
                  │ MSAL Token
┌─────────────────▼───────────────────────────────────┐
│            Identity Director Frontend                │
│              (Angular 14 + MSAL)                     │
├──────────────────────────────────────────────────────┤
│            Identity Director Backend                 │
│              (ASP.NET + MIM Service)                 │
└─────────────────┬───────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────┐
│              Azure SQL Database                      │
│               (MIM Service DB)                       │
└──────────────────────────────────────────────────────┘
```

## Step 1: Azure AD Application Registration

### 1.1 Register the Application

1. Navigate to [Azure Portal](https://portal.azure.com)
2. Go to **Azure Active Directory** → **App registrations**
3. Click **New registration**
4. Configure the application:
   - **Name**: Identity Director
   - **Supported account types**: Choose based on your requirements
     - Single tenant (your organization only)
     - Multi-tenant (any Azure AD directory)
     - Personal Microsoft accounts
   - **Redirect URI**: 
     - Platform: **Single-page application**
     - URI: `https://your-domain.com` (your Identity Director URL)

5. Click **Register** and note the following:
   - **Application (client) ID**: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
   - **Directory (tenant) ID**: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

### 1.2 Configure Authentication

1. In your app registration, go to **Authentication**
2. Under **Single-page application**, add redirect URIs:
   ```
   https://your-domain.com
   https://your-domain.com/auth
   https://your-domain.com/silent-renew.html
   ```
3. Configure **Implicit grant and hybrid flows**:
   - ✓ Access tokens (for implicit flows)
   - ✓ ID tokens (for implicit and hybrid flows)
4. Configure **Supported account types** as needed
5. Save changes

### 1.3 Configure API Permissions

1. Go to **API permissions**
2. Click **Add a permission**
3. Add required permissions:
   ```
   Microsoft Graph:
   - User.Read (Delegated)
   - User.ReadBasic.All (Delegated)
   - Directory.Read.All (Delegated)
   
   Custom API (if using):
   - Your MIM Service API scopes
   ```
4. Click **Grant admin consent** (if you have admin rights)

### 1.4 Configure Certificates & Secrets (Optional)

For service-to-service authentication:
1. Go to **Certificates & secrets**
2. Click **New client secret**
3. Add description and expiry
4. **Copy the secret value immediately** (won't be shown again)

## Step 2: Configure Identity Director for Cloud

### 2.1 Update Environment Configuration

Edit `src/environments/environment.cloudprod.ts`:

```typescript
export const environment = {
  production: true,
  Type: 'cloud',
  
  // Azure AD Configuration
  msalConfig: {
    auth: {
      clientId: 'YOUR-CLIENT-ID-HERE',
      authority: 'https://login.microsoftonline.com/YOUR-TENANT-ID',
      redirectUri: 'https://your-domain.com',
      postLogoutRedirectUri: 'https://your-domain.com',
      navigateToLoginRequestUrl: true
    },
    cache: {
      cacheLocation: 'sessionStorage',
      storeAuthStateInCookie: false
    },
    system: {
      loggerOptions: {
        loggerCallback: (level, message, containsPii) => {
          if (!containsPii) {
            console.log(message);
          }
        },
        logLevel: LogLevel.Warning,
        piiLoggingEnabled: false
      }
    }
  },
  
  // API Configuration
  apiConfig: {
    scopes: ['api://your-api-scope/access_as_user'],
    uri: 'https://your-api-endpoint.com'
  },
  
  // MIM Service Configuration
  mimServiceUrl: 'https://your-mim-service.com:5725',
  
  // Application Settings
  appInsightsKey: 'YOUR-APP-INSIGHTS-KEY', // Optional
  enableTelemetry: true,
  cloudDataEnabled: true
};
```

### 2.2 Configure Azure AD B2C (Alternative)

If using Azure AD B2C instead of standard Azure AD:

```typescript
export const environment = {
  production: true,
  Type: 'cloud',
  
  msalConfig: {
    auth: {
      clientId: 'YOUR-B2C-CLIENT-ID',
      authority: 'https://YOUR-TENANT.b2clogin.com/YOUR-TENANT.onmicrosoft.com/YOUR-POLICY',
      knownAuthorities: ['YOUR-TENANT.b2clogin.com'],
      redirectUri: 'https://your-domain.com',
      postLogoutRedirectUri: 'https://your-domain.com'
    },
    // ... rest of config
  },
  
  // B2C Policies
  b2cPolicies: {
    names: {
      signUpSignIn: 'B2C_1_SignUpSignIn',
      editProfile: 'B2C_1_EditProfile',
      resetPassword: 'B2C_1_ResetPassword'
    },
    authorities: {
      signUpSignIn: {
        authority: 'https://YOUR-TENANT.b2clogin.com/YOUR-TENANT.onmicrosoft.com/B2C_1_SignUpSignIn'
      },
      editProfile: {
        authority: 'https://YOUR-TENANT.b2clogin.com/YOUR-TENANT.onmicrosoft.com/B2C_1_EditProfile'
      },
      resetPassword: {
        authority: 'https://YOUR-TENANT.b2clogin.com/YOUR-TENANT.onmicrosoft.com/B2C_1_ResetPassword'
      }
    }
  }
};
```

### 2.3 Build for Cloud Deployment

```bash
# Install dependencies
npm install

# Build for cloud production
npm run build:cloudprod

# Or for cloud test environment
npm run build:cloudtest

# Output will be in dist/ folder
```

## Step 3: Azure Infrastructure Setup

### 3.1 Azure App Service Deployment

#### Create App Service
1. In Azure Portal, create new **App Service**
2. Configure:
   - **Name**: identity-director
   - **Runtime stack**: .NET 6 or .NET Framework 4.8
   - **Operating System**: Windows
   - **Region**: Your preferred region
   - **App Service Plan**: B2 or higher for production

#### Configure App Service
1. Go to **Configuration** → **Application settings**
2. Add settings:
   ```
   WEBSITE_NODE_DEFAULT_VERSION: 16.x
   ASPNETCORE_ENVIRONMENT: Production
   Type: cloud
   MIM_SERVICE_URL: https://your-mim-service:5725
   ```

3. Go to **Configuration** → **General settings**:
   - **Always On**: On
   - **HTTP Version**: 2.0
   - **Web sockets**: On (if needed)

### 3.2 Azure SQL Database Setup

1. Create Azure SQL Database for MIM Service
2. Configure firewall rules for App Service
3. Update connection string in MIM Service configuration:
   ```
   Server=your-server.database.windows.net;
   Database=MIMService;
   User ID=your-user;
   Password=your-password;
   Encrypt=True;
   TrustServerCertificate=False;
   ```

### 3.3 Deploy Application

#### Using Azure DevOps Pipeline
```yaml
trigger:
- master

pool:
  vmImage: 'windows-latest'

steps:
- task: NodeTool@0
  inputs:
    versionSpec: '16.x'

- script: |
    npm install
    npm run build:cloudprod
  displayName: 'Build Angular App'

- task: CopyFiles@2
  inputs:
    Contents: 'dist/**'
    TargetFolder: '$(Build.ArtifactStagingDirectory)'

- task: AzureWebApp@1
  inputs:
    azureSubscription: 'Your-Azure-Subscription'
    appName: 'identity-director'
    package: '$(Build.ArtifactStagingDirectory)'
```

#### Using GitHub Actions
```yaml
name: Deploy to Azure

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: windows-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '16'
    
    - name: Build
      run: |
        npm install
        npm run build:cloudprod
    
    - name: Deploy to Azure
      uses: azure/webapps-deploy@v2
      with:
        app-name: identity-director
        publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
        package: ./dist
```

## Step 4: SSL Certificate Configuration

### 4.1 Add Custom Domain
1. In App Service, go to **Custom domains**
2. Add your domain and validate ownership
3. Create CNAME or A record in your DNS

### 4.2 Configure SSL
1. Go to **TLS/SSL settings**
2. Upload your certificate or use App Service Managed Certificate
3. Create TLS/SSL binding for your domain
4. Enforce HTTPS Only

## Step 5: Configure CORS and Security

### 5.1 CORS Settings
In App Service **CORS** settings, add allowed origins:
```
https://your-domain.com
https://login.microsoftonline.com
https://your-tenant.b2clogin.com (if using B2C)
```

### 5.2 Security Headers
Add custom headers in `web.config`:
```xml
<system.webServer>
  <httpProtocol>
    <customHeaders>
      <add name="X-Frame-Options" value="SAMEORIGIN" />
      <add name="X-Content-Type-Options" value="nosniff" />
      <add name="X-XSS-Protection" value="1; mode=block" />
      <add name="Content-Security-Policy" 
           value="default-src 'self'; script-src 'self' 'unsafe-inline' https://login.microsoftonline.com; style-src 'self' 'unsafe-inline';" />
    </customHeaders>
  </httpProtocol>
</system.webServer>
```

## Step 6: Testing and Validation

### 6.1 Test Authentication Flow
1. Navigate to your Identity Director URL
2. Should redirect to Azure AD login
3. After authentication, should return to app
4. Verify user context is loaded

### 6.2 Verify API Connectivity
```javascript
// Browser console test
fetch('https://your-app.com/api/schema/Person', {
  headers: {
    'Authorization': 'Bearer ' + sessionStorage.getItem('msal.idtoken')
  }
}).then(r => r.json()).then(console.log)
```

### 6.3 Monitor Application
1. Check **Application Insights** for telemetry
2. Review **Log stream** in App Service
3. Monitor **Metrics** for performance

## Troubleshooting Cloud Deployment

### Common Issues

#### MSAL Authentication Fails
- Verify redirect URIs match exactly
- Check token cache location (sessionStorage vs localStorage)
- Ensure popups are not blocked
- Validate authority URL

#### CORS Errors
- Add all required origins to CORS settings
- Include trailing slashes consistently
- Check preflight OPTIONS requests

#### Token Expiration
- Implement token refresh logic
- Configure silent token renewal
- Handle interaction_required errors

#### Performance Issues
- Enable Application Insights
- Scale up App Service plan
- Implement Redis cache for sessions
- Use CDN for static assets

## Environment Variables Reference

| Variable | Description | Example |
|----------|-------------|---------|
| `Type` | Deployment type | `cloud` or `onprem` |
| `msalConfig.auth.clientId` | Azure AD app client ID | GUID |
| `msalConfig.auth.authority` | Azure AD authority URL | `https://login.microsoftonline.com/tenant` |
| `mimServiceUrl` | MIM Service endpoint | `https://mim.domain.com:5725` |
| `cloudDataEnabled` | Enable cloud-specific features | `true` |
| `appInsightsKey` | Application Insights key | Instrumentation key |

## Security Best Practices

1. **Use Managed Identities** for Azure resource access
2. **Enable MFA** for all administrative accounts
3. **Rotate secrets** regularly using Key Vault
4. **Implement IP restrictions** for sensitive endpoints
5. **Use Azure Front Door** for DDoS protection
6. **Enable audit logging** for compliance
7. **Implement least privilege** access model
8. **Use Azure Policy** for governance

## Next Steps

- [Configure Application Monitoring](Monitoring-Guide.md)
- [Setup CI/CD Pipeline](CI-CD-Setup.md)
- [Performance Tuning](Performance-Tuning.md)
- [Disaster Recovery Planning](Disaster-Recovery.md)