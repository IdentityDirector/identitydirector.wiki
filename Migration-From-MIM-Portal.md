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

### Compatibility Check

| Component | MIM Portal | Identity Director | Action Required |
|-----------|------------|-------------------|-----------------|
| RCDC XML | ✅ Supported | ✅ Supported | None |
| Custom Workflows | ✅ MIMWAL | ✅ MIMWAL | None |
| Portal Branding | CSS/Pictures | Color/Text | Configure |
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
| UocHtmlSummary | UocHtmlSummary | ✅ Enhanced UI |
| UocCaptionControl | UocCaptionControl | ✅ Direct mapping |

### Property Mappings

| RCDC Property | Identity Director Property | Changes |
|---------------|---------------------------|---------|
| my:AutoPostback | - | Not needed (auto-handled) |
| my:PromptedValue | DefaultValue | Simplified syntax |
| my:Hint | my:Hint | Moved to control level |
| my:HintPath | - | Use my:Hint with binding |
| my:Events | - | Not needed (auto-handled) |
| my:CustomData | - | Use Properties |

## Troubleshooting Guide

### Common Issues and Solutions

| Issue | Symptom | Solution |
|-------|---------|----------|
| Forms don't load | Blank page | Check RCDC XML validity |
| Bindings fail | No data displayed | Verify attribute names match schema |
| Expressions not working | Controls always visible/hidden | check syntax |
| Validation not triggering | Can save invalid data | Add validation properties |
| Permissions ignored | All fields editable | Add RightsLevel bindings |
| Workflows not firing | No requests created | Check MPR/Workflow configuration |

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
- Train users on new features

### DON'T ❌
- Migrate without testing
- Skip validation of critical forms
- Ignore permission testing
- Forget workflow dependencies
- Assume 100% compatibility


## Next Steps

After successful migration:

1. Explore [Control Properties Matrix](Control-Properties-Matrix) for new capabilities
2. Train team on [Dialog Configuration Language](Dialog-Configuration-Language)
