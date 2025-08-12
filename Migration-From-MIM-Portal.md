# Migration Guide from MIM Portal

This comprehensive guide helps organizations migrate from Microsoft Identity Manager (MIM) Portal with SharePoint to Identity Director, preserving existing configurations while gaining modern capabilities.

## Migration Overview

### Why Migrate to Identity Director?

| MIM Portal (SharePoint) | Identity Director | Benefits |
|------------------------|-------------------|----------|
| SharePoint dependency | Standalone Angular app | No SharePoint licensing/maintenance |
| RCDC XML configurations | Enhanced Dialog Configuration | Backward compatible + new features |
| Limited UI customization | Modern, responsive UI | Better user experience |
| Complex deployment | Simple deployment | Reduced infrastructure |
| IE11 focused | Modern browser support | Chrome, Edge, Firefox, Safari |
| Basic search | Advanced search with filters | Improved productivity |
| Limited mobile support | Fully responsive | Mobile-friendly |

### Migration Strategy Options

#### Option 1: Direct Migration (Recommended)
- Keep existing RCDC configurations
- Identity Director reads them directly
- Add enhancements incrementally

#### Option 2: Gradual Enhancement
- Start with existing RCDCs
- Gradually update to new features
- Maintain backward compatibility

#### Option 3: Full Transformation
- Convert all RCDCs to optimized format
- Leverage all new capabilities
- Best for greenfield deployments

## Pre-Migration Assessment

### Inventory Checklist

```
□ List all ObjectVisualizationConfiguration resources
□ Document custom RCDCs
□ Identify workflow dependencies
□ Map custom portal pages
□ Document portal customizations
□ List integrated systems
□ Review user permissions
□ Assess data volume
```

### Compatibility Check

| Component | MIM Portal | Identity Director | Action Required |
|-----------|------------|-------------------|-----------------|
| RCDC XML | ✅ Supported | ✅ Supported | None |
| Custom Workflows | ✅ MIMWAL | ✅ MIMWAL | None |
| Portal Branding | CSS/Master Pages | Themes/CSS | Recreate theme |
| Custom Pages | ASPX | Angular Components | Rebuild |
| Web Parts | SharePoint | Not applicable | Find alternatives |
| Authentication | Windows/Forms | Windows/ADFS/Azure AD | Configure |

## RCDC to Dialog Configuration Mapping

### Control Type Mappings

| MIM Portal RCDC Control | Identity Director Control | Notes |
|------------------------|--------------------------|-------|
| UocTextBox | UocTextBox | ✅ Direct mapping |
| UocLabel | UocLabel | ✅ Direct mapping |
| UocCheckBox | UocCheckBox | ✅ Direct mapping |
| UocRadioButton | UocSimpleRadioButton | ✅ Direct mapping |
| UocRadioButtonList | UocRadioButtonList | ✅ Direct mapping |
| UocDropDownList | UocDropDownList | ✅ Direct mapping |
| UocListView | UocListView | ✅ Enhanced features |
| UocIdentityPicker | UocIdentityPicker | ✅ Enhanced UI |
| UocDateTimeControl | UocDateTimeControl | ✅ Direct mapping |
| UocHyperlink | UocHyperLink | ✅ Direct mapping |
| UocCommonMultiValueControl | UocCommonMultiValueControl | ✅ Direct mapping |
| UocFileDownload | UocFileDownload | ✅ Direct mapping |
| UocFileUpload | UocFileUpload | ✅ Enhanced |
| UocFilterBuilder | UocFilterBuilder | ✅ Enhanced UI |
| UocHtmlSummary | UocHtmlSummary | ⚠️ Limited support |
| UocCaptionControl | UocCaptionControl | ✅ Direct mapping |

### Property Mappings

| RCDC Property | Identity Director Property | Changes |
|---------------|---------------------------|---------|
| my:AutoPostback | - | Not needed (auto-handled) |
| my:PromptedValue | DefaultValue | Simplified syntax |
| my:Hint | my:Hint | Moved to control level |
| my:HintPath | - | Use my:Hint with binding |
| my:ExpandedView | ExpandArea | Renamed |
| my:Events | - | Not supported |
| my:CustomData | - | Use Properties |

### Expression Syntax Differences

#### MIM Portal RCDC
```xml
<!-- Visibility expression -->
<my:Visible>{Binding Source=schema, Path=EmployeeType.Value, Mode=OneWay} = 'Contractor'</my:Visible>

<!-- Concatenation -->
<my:Value>{Binding Source=object, Path=FirstName, Mode=OneWay} + ' ' + {Binding Source=object, Path=LastName, Mode=OneWay}</my:Value>
```

#### Identity Director
```xml
<!-- Visibility expression -->
<my:Visible>%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor'_END%</my:Visible>

<!-- Concatenation -->
<my:Value>%EXP_{Binding Source=object, Path=FirstName} + ' ' + {Binding Source=object, Path=LastName}_END%</my:Value>
```

## Step-by-Step Migration Process

### Phase 1: Environment Setup

#### 1.1 Install Identity Director
```powershell
# Download installer
Invoke-WebRequest -Uri "https://identitydirector.com/download" -OutFile "IDSetup.exe"

# Run installation
.\IDSetup.exe /quiet /config="production"
```

#### 1.2 Configure Connection
```json
// appsettings.json
{
  "MIMService": {
    "BaseUrl": "http://mimservice:5725",
    "Authentication": "Windows"
  }
}
```

#### 1.3 Verify Connectivity
```powershell
# Test MIM Service connection
curl http://localhost:5000/api/health
```

### Phase 2: Export Existing Configurations

#### 2.1 Export RCDCs via PowerShell
```powershell
# Connect to FIM Service
Set-Location "C:\Program Files\Microsoft Forefront Identity Manager\2010\Service"
Add-PSSnapin FIMAutomation

# Export all ObjectVisualizationConfigurations
$configs = Export-FIMConfig -OnlyBaseResources -CustomConfig "/ObjectVisualizationConfiguration"
$configs | ConvertFrom-FIMResource -OutVariable OVCs

# Save to files
foreach ($ovc in $OVCs) {
    $filename = "$($ovc.DisplayName).xml"
    $ovc.ConfigurationData | Out-File $filename -Encoding UTF8
}
```

#### 2.2 Document Custom Configurations
```powershell
# Generate configuration report
$report = @()
foreach ($ovc in $OVCs) {
    $report += [PSCustomObject]@{
        DisplayName = $ovc.DisplayName
        TargetObjectType = $ovc.TargetObjectType
        AppliesToCreate = $ovc.AppliesToCreate
        AppliesToEdit = $ovc.AppliesToEdit
        AppliesToView = $ovc.AppliesToView
    }
}
$report | Export-Csv "RCDC_Inventory.csv" -NoTypeInformation
```

### Phase 3: Configuration Migration

#### 3.1 Basic RCDC (No Changes Needed)
```xml
<!-- This RCDC works in both systems -->
<my:ObjectControlConfiguration>
  <my:ObjectDataSource my:TypeName="PrimaryResourceObjectDataSource" my:Name="object"/>
  <my:Panel>
    <my:Grouping my:Name="Basic" my:Caption="Basic Information">
      <my:Control my:TypeName="UocTextBox" my:Name="DisplayName">
        <my:Properties>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DisplayName}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=DisplayName}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

#### 3.2 Enhanced Configuration (With New Features)
```xml
<!-- Enhanced version with Identity Director features -->
<my:ObjectControlConfiguration>
  <my:Panel>
    <my:Grouping my:Name="Basic" my:Caption="Basic Information">
      <my:Control my:TypeName="UocTextBox" 
                  my:Name="DisplayName"
                  my:Caption="{Binding Source=schema, Path=DisplayName.DisplayName}"
                  my:Description="{Binding Source=schema, Path=DisplayName.Description}"
                  my:RightsLevel="{Binding Source=rights, Path=DisplayName}">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="MaxLength" my:Value="100"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DisplayName}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=DisplayName}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

### Phase 4: Testing

#### 4.1 Validation Testing
```powershell
# Test RCDC rendering
$testUsers = @("user1", "user2", "user3")
foreach ($user in $testUsers) {
    # Navigate to edit form
    Start-Process "http://identitydirector/Person/$user/edit"
    
    # Verify form loads
    Read-Host "Press Enter after verifying form for $user"
}
```

#### 4.2 Functional Testing Checklist
```
□ Forms load correctly
□ Data bindings work
□ Validation functions
□ Permissions respected
□ Workflows trigger
□ Search works
□ Exports function
```

### Phase 5: Migration Completion

#### 5.1 Update DNS/Load Balancer
```powershell
# Update DNS to point to Identity Director
Update-DnsRecord -Name "mim.company.com" -Type "A" -Value "10.0.0.50"
```

#### 5.2 Decommission SharePoint (Optional)
```powershell
# After successful migration
# Backup SharePoint content database
Backup-SPSite -Identity "http://mimportal" -Path "MIMPortal_Final_Backup.bak"

# Stop SharePoint services
Stop-Service SPAdminV4
Stop-Service SPTimerV4
Stop-Service W3SVC
```

## Common Migration Patterns

### Pattern 1: Simple Form Migration

#### MIM Portal RCDC
```xml
<my:ObjectControlConfiguration>
  <my:ObjectDataSource my:TypeName="PrimaryResourceObjectDataSource" my:Name="object"/>
  <my:Panel my:AutoValidate="true">
    <my:Grouping my:Name="BasicInfo" my:Caption="User Information">
      <my:Control my:TypeName="UocTextBox" my:Name="FirstName" my:Caption="First Name">
        <my:Properties>
          <my:Property my:Name="Text" my:Value="{Binding Source=object, Path=FirstName, Mode=TwoWay}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

#### Identity Director (Direct)
```xml
<!-- Works as-is, but can be enhanced -->
<my:ObjectControlConfiguration>
  <my:Panel>
    <my:Grouping my:Name="BasicInfo" my:Caption="User Information">
      <my:Control my:TypeName="UocTextBox" my:Name="FirstName" my:Caption="First Name">
        <my:Properties>
          <my:Property my:Name="Text" my:Value="{Binding Source=object, Path=FirstName}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

### Pattern 2: Complex Validation Migration

#### MIM Portal RCDC
```xml
<my:Control my:TypeName="UocTextBox" my:Name="Email">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="{Binding Source=object, Path=Email}"/>
    <!-- Limited validation -->
  </my:Properties>
</my:Control>
```

#### Identity Director (Enhanced)
```xml
<my:Control my:TypeName="UocTextBox" my:Name="Email">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="RegularExpression" 
                 my:Value="^[a-zA-Z0-9._%+-]+@company\.com$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Must be a valid company.com email"/>
    <my:Property my:Name="UniquenessValidationXPath" 
                 my:Value="/Person[Email='%VALUE%']"/>
    <my:Property my:Name="UniquenessErrorMessage" 
                 my:Value="Email already exists"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Email}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Email}"/>
  </my:Properties>
</my:Control>
```

### Pattern 3: Conditional Logic Migration

#### MIM Portal RCDC
```xml
<!-- Limited conditional support -->
<my:Control my:TypeName="UocTextBox" my:Name="ContractEnd">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
  </my:Properties>
</my:Control>
```

#### Identity Director (With Conditions)
```xml
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="ContractEnd"
            my:Caption="Contract End Date"
            my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor'_END%">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="MinValue" my:Value="%Today%"/>
    <my:Property my:Name="MaxValue" my:Value="%FromToday_365%"/>
    <my:Property my:Name="DefaultValue" my:Value="%FromToday_90%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting Guide

### Common Issues and Solutions

| Issue | Symptom | Solution |
|-------|---------|----------|
| Forms don't load | Blank page | Check RCDC XML validity |
| Bindings fail | No data displayed | Verify attribute names match schema |
| Expressions not working | Controls always visible/hidden | Update to new expression syntax |
| Validation not triggering | Can save invalid data | Add validation properties |
| Permissions ignored | All fields editable | Add RightsLevel bindings |
| Workflows not firing | No requests created | Check MPR/Workflow configuration |

### Migration Validation Script

```powershell
# Validate migrated configurations
function Test-MigratedConfig {
    param($ConfigName)
    
    $tests = @{
        "XML Valid" = Test-XmlValidity
        "Bindings Correct" = Test-Bindings
        "Controls Mapped" = Test-ControlTypes
        "Expressions Updated" = Test-Expressions
    }
    
    foreach ($test in $tests.GetEnumerator()) {
        $result = & $test.Value -Config $ConfigName
        Write-Host "$($test.Key): $(if($result){'✅ PASS'}else{'❌ FAIL'})"
    }
}
```

### Rollback Plan

```powershell
# If migration fails, rollback procedure
function Invoke-MigrationRollback {
    # 1. Update DNS back to SharePoint
    Update-DnsRecord -Name "mim.company.com" -Value "10.0.0.10"
    
    # 2. Start SharePoint services
    Start-Service SPAdminV4, SPTimerV4, W3SVC
    
    # 3. Notify users
    Send-Email -To "allusers@company.com" -Subject "Portal Rollback"
    
    # 4. Document issues for retry
    New-MigrationReport -Status "Rollback" -Issues $issues
}
```

## Feature Comparison Matrix

| Feature | MIM Portal | Identity Director | Migration Impact |
|---------|------------|-------------------|------------------|
| **UI Framework** | SharePoint 2016 | Angular 14 | Full UI refresh |
| **Browser Support** | IE11, Edge Legacy | Modern browsers | Better compatibility |
| **Mobile Support** | Limited | Full responsive | Improved mobile UX |
| **Search** | Basic | Advanced with filters | Enhanced productivity |
| **Bulk Operations** | Limited | Full support | New capability |
| **Export** | XML only | CSV, JSON, XML | More options |
| **Themes** | SharePoint themes | Material Design | Modern look |
| **Performance** | Page reloads | SPA with caching | Faster |
| **Customization** | ASPX pages | Angular components | Different approach |
| **Authentication** | Windows/Forms | Windows/ADFS/OAuth | More options |

## Best Practices

### DO ✅
- Test thoroughly in non-production first
- Keep backups of all RCDCs
- Document customizations
- Train users on new features
- Monitor performance after migration
- Use phased rollout approach

### DON'T ❌
- Migrate without testing
- Skip validation of critical forms
- Ignore permission testing
- Forget workflow dependencies
- Decommission SharePoint immediately
- Assume 100% compatibility

## Post-Migration Optimization

### Performance Tuning
```json
// Optimize caching
{
  "Cache": {
    "DialogConfiguration": 3600,
    "Schema": 86400,
    "Resources": 300
  }
}
```

### Enhanced Features to Enable
```xml
<!-- Add after migration -->
- Real-time validation
- Advanced search filters
- Bulk operations
- Mobile optimizations
- Keyboard shortcuts
- Auto-save drafts
```

## Migration Timeline Example

```
Week 1-2: Assessment & Planning
  ├─ Inventory RCDCs
  ├─ Document customizations
  └─ Plan migration strategy

Week 3-4: Environment Setup
  ├─ Install Identity Director
  ├─ Configure connections
  └─ Setup test environment

Week 5-6: Configuration Migration
  ├─ Export RCDCs
  ├─ Test compatibility
  └─ Apply enhancements

Week 7-8: Testing
  ├─ Functional testing
  ├─ User acceptance testing
  └─ Performance testing

Week 9: Deployment
  ├─ Production deployment
  ├─ DNS updates
  └─ User training

Week 10: Stabilization
  ├─ Monitor issues
  ├─ Fine-tune performance
  └─ Gather feedback
```

## Next Steps

After successful migration:

1. Review [Advanced Patterns](Advanced-Patterns) for optimization opportunities
2. Explore [Control Properties Matrix](Control-Properties-Matrix) for new capabilities
3. Study [Frontend Architecture](Frontend-Architecture) for customization options
4. Train team on [Dialog Configuration Language](Dialog-Configuration-Language)

## Support Resources

- Migration assistance: support@identitydirector.com
- Community forum: https://community.identitydirector.com
- Documentation: https://docs.identitydirector.com
- Training videos: https://training.identitydirector.com