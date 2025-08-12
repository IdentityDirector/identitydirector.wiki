# Developer Setup Guide

This guide will help you set up a local development environment for Identity Director, covering both frontend (Angular) and backend (.NET/MIM Service) development.

## Prerequisites

### Required Software

| Software | Version | Download | Purpose |
|----------|---------|----------|---------|
| **Node.js** | 16.14+ or 18.10+ | [nodejs.org](https://nodejs.org/) | JavaScript runtime |
| **npm** | 8.0+ | Included with Node.js | Package manager |
| **Git** | 2.30+ | [git-scm.com](https://git-scm.com/) | Version control |
| **Visual Studio Code** | Latest | [code.visualstudio.com](https://code.visualstudio.com/) | Primary IDE |
| **Visual Studio 2022** | Community+ | [visualstudio.com](https://visualstudio.microsoft.com/) | Backend development |
| **.NET Framework** | 4.8 | [Microsoft](https://dotnet.microsoft.com/download/dotnet-framework) | Backend runtime |
| **.NET SDK** | 6.0+ | [dotnet.microsoft.com](https://dotnet.microsoft.com/) | Modern .NET development |
| **IIS Express** | 10.0+ | Included with Visual Studio | Local web server |
| **SQL Server** | 2016+ | [Developer Edition](https://www.microsoft.com/sql-server/sql-server-downloads) | Database |
| **MIM Service** | 2016 SP2+ | Microsoft Volume Licensing | Identity management |

### Recommended Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Angular CLI** | Angular development | `npm install -g @angular/cli@14` |
| **TypeScript** | TypeScript compiler | `npm install -g typescript` |
| **Windows Terminal** | Modern terminal | Microsoft Store |
| **Postman** | API testing | [postman.com](https://www.postman.com/) |
| **Git Extensions** | Git GUI | [gitextensions.github.io](https://gitextensions.github.io/) |
| **Redux DevTools** | State debugging | Chrome Extension |

## Step 1: Environment Setup

### 1.1 Install Node.js and npm

1. Download Node.js LTS from [nodejs.org](https://nodejs.org/)
2. Run installer (npm is included)
3. Verify installation:
   ```bash
   node --version  # Should output v16.14.0 or higher
   npm --version   # Should output 8.0.0 or higher
   ```

4. Configure npm for corporate proxy (if needed):
   ```bash
   npm config set proxy http://proxy.company.com:8080
   npm config set https-proxy http://proxy.company.com:8080
   npm config set registry https://registry.npmjs.org/
   ```

### 1.2 Install Angular CLI

```bash
# Install Angular CLI globally
npm install -g @angular/cli@14.2.6

# Verify installation
ng version

# Expected output:
# Angular CLI: 14.2.6
# Node: 16.x.x
# Package Manager: npm 8.x.x
```

### 1.3 Install Git

1. Download from [git-scm.com](https://git-scm.com/)
2. During installation:
   - Choose "Git from the command line and also from 3rd-party software"
   - Select "Use Visual Studio Code as Git's default editor"
   - Choose "Override the default branch name" → main
3. Configure Git:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@company.com"
   git config --global core.autocrlf true  # For Windows
   ```

## Step 2: Clone and Setup Project

### 2.1 Clone Repository

```bash
# Clone the repository
git clone https://github.com/IdentityDirector/identitydirector.git
cd identitydirector

# Or clone from Azure DevOps
git clone https://ocgat.visualstudio.com/Identity%20Director/_git/Identity%20Director
```

### 2.2 Install Dependencies

```bash
# Install npm packages
npm install

# If you encounter errors, try:
npm cache clean --force
npm install --legacy-peer-deps

# Install Angular CLI locally (if not installed globally)
npm install @angular/cli@14.2.6 --save-dev
```

### 2.3 Setup Environment Files

Create local environment configuration:

```bash
# Copy the template
cp src/environments/environment.dev.ts src/environments/environment.local.ts
```

Edit `src/environments/environment.local.ts`:

```typescript
export const environment = {
  production: false,
  Type: 'onprem',  // or 'cloud' for MSAL testing
  
  // Local MIM Service
  mimServiceUrl: 'http://localhost:5725',
  mimServiceAccount: 'DOMAIN\\MIMService',
  
  // For cloud development (optional)
  msalConfig: {
    auth: {
      clientId: 'YOUR-DEV-CLIENT-ID',
      authority: 'https://login.microsoftonline.com/YOUR-TENANT',
      redirectUri: 'http://localhost:4200'
    }
  },
  
  // Development settings
  enableDebugMode: true,
  logLevel: 'debug',
  apiTimeout: 30000,
  
  // Feature flags
  enableHotReload: true,
  enableSourceMaps: true,
  enableMockData: false  // Set to true to use mock data
};
```

## Step 3: VS Code Configuration

### 3.1 Install Extensions

Required VS Code extensions:

```json
{
  "recommendations": [
    "angular.ng-template",           // Angular Language Service
    "esbenp.prettier-vscode",        // Code formatter
    "dbaeumer.vscode-eslint",        // Linting
    "christian-kohler.path-intellisense", // Path autocomplete
    "formulahendry.auto-rename-tag", // Auto rename HTML tags
    "msjsdiag.debugger-for-chrome",  // Chrome debugging
    "ms-vscode.vscode-typescript-tslint-plugin", // TSLint
    "cyrilletuzi.angular-schematics", // Angular schematics
    "johnpapa.angular2",             // Angular snippets
    "natewallace.angular2-inline",   // Inline templates/styles
    "steoates.autoimport",           // Auto import
    "streetsidesoftware.code-spell-checker" // Spell checker
  ]
}
```

### 3.2 VS Code Settings

Create `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
    "source.organizeImports": true
  },
  "typescript.updateImportsOnFileMove.enabled": "always",
  "typescript.preferences.importModuleSpecifier": "relative",
  "files.exclude": {
    "**/.git": true,
    "**/.DS_Store": true,
    "**/node_modules": true,
    "**/dist": true,
    "**/.angular": true
  },
  "angular.enable-strict-mode-prompt": false,
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[html]": {
    "editor.defaultFormatter": "vscode.html-language-features"
  },
  "[scss]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

### 3.3 Launch Configuration

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "ng serve",
      "type": "chrome",
      "request": "launch",
      "preLaunchTask": "npm: start",
      "url": "http://localhost:4200",
      "webRoot": "${workspaceFolder}",
      "sourceMapPathOverrides": {
        "webpack:/*": "${webRoot}/*",
        "/./*": "${webRoot}/*",
        "/src/*": "${webRoot}/src/*",
        "/*": "*",
        "/./~/*": "${webRoot}/node_modules/*"
      }
    },
    {
      "name": "ng test",
      "type": "chrome",
      "request": "launch",
      "preLaunchTask": "npm: test",
      "url": "http://localhost:9876/debug.html",
      "webRoot": "${workspaceFolder}"
    },
    {
      "name": "ng e2e",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/node_modules/protractor/bin/protractor",
      "args": ["${workspaceFolder}/e2e/protractor.conf.js"]
    }
  ]
}
```

### 3.4 Tasks Configuration

Create `.vscode/tasks.json`:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "npm",
      "script": "start",
      "isBackground": true,
      "problemMatcher": {
        "owner": "typescript",
        "pattern": "$tsc",
        "background": {
          "activeOnStart": true,
          "beginsPattern": {
            "regexp": "(.*?)"
          },
          "endsPattern": {
            "regexp": "Compiled |Failed to compile."
          }
        }
      },
      "label": "npm: start",
      "detail": "ng serve"
    },
    {
      "type": "npm",
      "script": "test",
      "isBackground": true,
      "problemMatcher": {
        "owner": "typescript",
        "pattern": "$tsc",
        "background": {
          "activeOnStart": true,
          "beginsPattern": {
            "regexp": "(.*?)"
          },
          "endsPattern": {
            "regexp": "bundle generation complete"
          }
        }
      }
    }
  ]
}
```

## Step 4: Development Workflow

### 4.1 Running the Application

```bash
# Development server (http://localhost:4200)
npm start

# Development with specific environment
npm run start:local

# Development with hot module replacement
npm run start:hmr

# Development with production build (for testing)
npm run start:prod
```

### 4.2 Building the Application

```bash
# Development build
npm run build

# Production build
npm run build:prod

# Cloud production build
npm run build:cloudprod

# Build with bundle analyzer
npm run build:stats
ng build --stats-json
webpack-bundle-analyzer dist/stats.json
```

### 4.3 Running Tests

```bash
# Unit tests with Karma
npm test

# Unit tests with coverage
npm run test:coverage

# E2E tests (if configured)
npm run e2e

# Linting
npm run lint

# Format code
npm run format
```

### 4.4 Code Generation

```bash
# Generate a new component
ng generate component features/my-feature
# or shorthand
ng g c features/my-feature

# Generate a service
ng g service services/my-service

# Generate a module
ng g module features/my-feature --routing

# Generate a directive
ng g directive directives/my-directive

# Generate a pipe
ng g pipe pipes/my-pipe

# Generate a guard
ng g guard guards/auth --implements CanActivate
```

## Step 5: Backend Development Setup

### 5.1 MIM Service Configuration

1. Install MIM Service locally (development instance)
2. Configure connection string in `web.config`:
   ```xml
   <connectionStrings>
     <add name="FIMService" 
          connectionString="Data Source=localhost;Initial Catalog=FIMService;Integrated Security=True" />
   </connectionStrings>
   ```

### 5.2 IIS Express Configuration

1. In Visual Studio, open Identity Director solution
2. Right-click project → Properties → Web
3. Configure:
   - Project URL: `http://localhost:5000`
   - Enable Windows Authentication
   - Disable Anonymous Authentication

### 5.3 Debugging Backend

1. Set breakpoints in Visual Studio
2. Press F5 to start debugging
3. Frontend will call `http://localhost:5000/api/*`

## Step 6: Database Setup

### 6.1 Local SQL Server

```sql
-- Create development database
CREATE DATABASE FIMService_Dev;
GO

-- Restore from production backup (sanitized)
RESTORE DATABASE FIMService_Dev 
FROM DISK = 'C:\Backups\FIMService_Sanitized.bak'
WITH REPLACE,
MOVE 'FIMService' TO 'C:\SQL\Data\FIMService_Dev.mdf',
MOVE 'FIMService_log' TO 'C:\SQL\Logs\FIMService_Dev.ldf';
GO

-- Create development user
CREATE LOGIN [DevUser] WITH PASSWORD = 'Dev@Pass123';
CREATE USER [DevUser] FOR LOGIN [DevUser];
GRANT db_owner TO [DevUser];
GO
```

### 6.2 Mock Data Setup

Create `src/assets/mock-data/`:
```json
// schema.json
{
  "Person": {
    "attributes": [
      {
        "name": "DisplayName",
        "type": "String",
        "required": true
      },
      {
        "name": "AccountName",
        "type": "String",
        "required": true,
        "unique": true
      }
    ]
  }
}

// sample-person.json
{
  "ObjectID": "7fb2b853-24f0-4498-9534-4e10589723c4",
  "DisplayName": "John Doe",
  "AccountName": "jdoe",
  "Email": "john.doe@company.com"
}
```

## Step 7: Debugging

### 7.1 Chrome DevTools

1. Open Chrome DevTools (F12)
2. Enable source maps in Settings
3. Use debugger statements:
   ```typescript
   debugger; // Breakpoint in code
   console.log('Debug data:', data);
   console.table(arrayData);
   console.time('Performance');
   // ... code
   console.timeEnd('Performance');
   ```

### 7.2 Angular DevTools

1. Install Angular DevTools Chrome extension
2. Use to inspect:
   - Component tree
   - Change detection cycles
   - Router state
   - Dependency injection

### 7.3 Redux DevTools (if using NgRx)

1. Install Redux DevTools Chrome extension
2. Configure in app:
   ```typescript
   StoreModule.forRoot(reducers, {
     metaReducers,
     runtimeChecks: {
       strictStateImmutability: true,
       strictActionImmutability: true
     }
   }),
   StoreDevtoolsModule.instrument({
     maxAge: 25,
     logOnly: environment.production
   })
   ```

## Step 8: Common Development Tasks

### 8.1 Adding a New Feature Module

```bash
# Generate feature module with routing
ng g module features/user-management --routing

# Generate components
ng g c features/user-management/user-list
ng g c features/user-management/user-detail
ng g c features/user-management/user-edit

# Generate service
ng g service features/user-management/services/user

# Update routing
```

### 8.2 Adding a New Control

1. Create control component:
   ```typescript
   // src/app/resource/detail/controls/ctrl-mycontrol.component.ts
   import { Component } from '@angular/core';
   import { AbstractControlComponent } from './abstract-control.component';
   
   @Component({
     selector: 'ctrl-mycontrol',
     templateUrl: './ctrl-mycontrol.component.html'
   })
   export class CtrlMyControlComponent extends AbstractControlComponent {
     // Implementation
   }
   ```

2. Register in module
3. Add to control switch in viewtab.component.html

### 8.3 Working with Observables

```typescript
// Best practices for RxJS
import { Subject, takeUntil } from 'rxjs';

export class MyComponent implements OnDestroy {
  private destroy$ = new Subject<void>();
  
  ngOnInit() {
    this.service.getData()
      .pipe(
        takeUntil(this.destroy$),
        map(data => this.transform(data)),
        catchError(error => {
          console.error('Error:', error);
          return of(null);
        })
      )
      .subscribe(data => {
        this.data = data;
      });
  }
  
  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

## Step 9: Performance Optimization

### 9.1 Development Build Optimization

```json
// angular.json development configuration
{
  "development": {
    "buildOptimizer": false,
    "optimization": false,
    "vendorChunk": true,
    "extractLicenses": false,
    "sourceMap": true,
    "namedChunks": true,
    "aot": true  // Keep AOT for error checking
  }
}
```

### 9.2 Hot Module Replacement

```bash
# Install HMR
npm install --save-dev @angular-builders/custom-webpack

# Configure for faster development
ng serve --hmr
```

## Step 10: Troubleshooting Development Issues

### Common Issues and Solutions

| Issue | Solution |
|-------|----------|
| `npm install` fails | Clear cache: `npm cache clean --force` |
| Port 4200 in use | Change port: `ng serve --port 4201` |
| CORS errors | Configure proxy: Create `proxy.conf.json` |
| Memory issues | Increase Node memory: `node --max_old_space_size=8192` |
| Slow builds | Disable source maps: `ng build --source-map=false` |
| Module not found | Check tsconfig paths, restart IDE |

### Proxy Configuration

Create `proxy.conf.json`:
```json
{
  "/api/*": {
    "target": "http://localhost:5725",
    "secure": false,
    "changeOrigin": true,
    "logLevel": "debug"
  },
  "/Service/*": {
    "target": "http://localhost:5725",
    "secure": false,
    "changeOrigin": true
  }
}
```

Use with: `ng serve --proxy-config proxy.conf.json`

## Best Practices

### Code Quality
1. **Use TypeScript strict mode** - Enable all strict checks
2. **Follow Angular style guide** - angular.io/guide/styleguide
3. **Write unit tests** - Aim for 80% coverage
4. **Use linting** - Run before commits
5. **Document complex logic** - Use JSDoc comments

### Git Workflow
1. **Branch naming**: `feature/`, `bugfix/`, `hotfix/`
2. **Commit messages**: Use conventional commits
3. **Pull requests**: Require code review
4. **Rebase over merge**: Keep history clean

### Performance
1. **Use OnPush change detection** where possible
2. **Lazy load modules** for large features
3. **Implement virtual scrolling** for long lists
4. **Use trackBy** functions in *ngFor
5. **Optimize bundle size** - analyze regularly

## Resources

- [Angular Documentation](https://angular.io/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [RxJS Documentation](https://rxjs.dev/)
- [Angular Material](https://material.angular.io/)
- [Identity Director Wiki](https://github.com/IdentityDirector/identitydirector/wiki)

## Getting Help

- **Team Chat**: Microsoft Teams - Identity Director channel
- **Issues**: GitHub Issues or Azure DevOps
- **Wiki**: Internal wiki for domain-specific knowledge
- **Stack Overflow**: Tag with `identity-director`