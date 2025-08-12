# UocHyperLink

The hyperlink control creates clickable links to external URLs, internal resources, or other dialog pages. It supports both static URLs and dynamic references to Identity Director objects.

## Overview

The UocHyperLink offers:
- **External Links**: Navigate to web URLs
- **Internal References**: Link to Identity Director resources
- **Dynamic URLs**: Build URLs from bound data
- **Target Control**: Open in new window/tab
- **Conditional Display**: Show/hide based on permissions
- **Custom Styling**: Control appearance and hover effects
- **Download Links**: Trigger file downloads

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocHyperLink" |
| my:Name | No | String | - | Unique identifier for the control |
| my:Caption | No | String/Binding | - | Label text before the link |
| my:Description | No | String/Binding | - | Tooltip text |
| my:RightsLevel | No | Binding | - | Permission level required |
| my:Visible | No | Boolean/Expression | true | Control visibility |
| my:Enabled | No | Boolean/Expression | true | Control enabled state |

## Properties

### Core Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **Text** | String/Binding | Yes | - | Display text for the link |
| **NavigateUrl** | String/Binding | No* | - | Target URL for navigation |
| **ObjectReference** | Binding | No* | - | Reference to Identity Director resource |
| **Target** | String | No | _self | Link target (_self, _blank, _parent, _top) |

*Use either NavigateUrl OR ObjectReference, not both

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **TextColor** | String | No | - | Link text color (CSS color) |
| **HoverColor** | String | No | - | Color on hover (CSS color) |
| **TextDecoration** | String | No | underline | Text decoration style |
| **FontWeight** | String | No | normal | Font weight (normal, bold) |
| **IconUrl** | String | No | - | Icon to display before text |
| **IconPosition** | String | No | left | Icon position (left, right) |

### Behavior Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ShowInNewWindow** | Boolean | No | false | Open in new window/tab |
| **DownloadFile** | Boolean | No | false | Trigger download instead of navigation |
| **ConfirmMessage** | String | No | - | Confirmation prompt before navigation |
| **TrackClick** | Boolean | No | false | Log click events |

## Usage Examples

### Basic External Link

```xml
<my:Control my:TypeName="UocHyperLink" 
            my:Name="CompanyWebsite"
            my:Caption="Company Website:">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="Visit our website"/>
    <my:Property my:Name="NavigateUrl" my:Value="https://www.example.com"/>
    <my:Property my:Name="Target" my:Value="_blank"/>
  </my:Properties>
</my:Control>
```

### Resource Reference Link

```xml
<my:Control my:TypeName="UocHyperLink" 
            my:Name="ManagerLink"
            my:Caption="Manager:">
  <my:Properties>
    <my:Property my:Name="ObjectReference" my:Value="{Binding Source=object, Path=Manager}"/>
    <my:Property my:Name="Text" my:Value="{Binding Source=object, Path=Manager/DisplayName}"/>
  </my:Properties>
</my:Control>
```

### Dynamic URL from Binding

```xml
<my:Control my:TypeName="UocHyperLink" 
            my:Name="ProfileLink"
            my:Caption="View Profile:">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="Open in HR System"/>
    <my:Property my:Name="NavigateUrl" 
                 my:Value="%EXP_'https://hr.example.com/employee/' + 
                          {Binding Source=object, Path=EmployeeID}_END%"/>
    <my:Property my:Name="ShowInNewWindow" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Download Link

```xml
<my:Control my:TypeName="UocHyperLink" 
            my:Name="DownloadReport"
            my:Caption="Report:">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="Download Monthly Report"/>
    <my:Property my:Name="NavigateUrl" 
                 my:Value="{Binding Source=object, Path=ReportUrl}"/>
    <my:Property my:Name="DownloadFile" my:Value="true"/>
    <my:Property my:Name="IconUrl" my:Value="layoutAssets/icons/download.png"/>
  </my:Properties>
</my:Control>
```

### Email Link

```xml
<my:Control my:TypeName="UocHyperLink" 
            my:Name="EmailLink"
            my:Caption="Contact:">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="{Binding Source=object, Path=Email}"/>
    <my:Property my:Name="NavigateUrl" 
                 my:Value="%EXP_'mailto:' + {Binding Source=object, Path=Email}_END%"/>
    <my:Property my:Name="IconUrl" my:Value="layoutAssets/icons/email.png"/>
  </my:Properties>
</my:Control>
```

### Conditional Link with Confirmation

```xml
<my:Control my:TypeName="UocHyperLink" 
            my:Name="ResetPasswordLink"
            my:Caption="Actions:"
            my:Visible="{Binding Source=rights, Path=ResetPassword}">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="Reset Password"/>
    <my:Property my:Name="NavigateUrl" 
                 my:Value="%EXP_'/reset-password?user=' + 
                          {Binding Source=object, Path=AccountName}_END%"/>
    <my:Property my:Name="ConfirmMessage" 
                 my:Value="Are you sure you want to reset this user's password?"/>
    <my:Property my:Name="TextColor" my:Value="#CC0000"/>
  </my:Properties>
</my:Control>
```

### Group Membership Links

```xml
<my:Control my:TypeName="UocHyperLink" 
            my:Name="GroupLink"
            my:Caption="Primary Group:">
  <my:Properties>
    <my:Property my:Name="ObjectReference" 
                 my:Value="{Binding Source=object, Path=PrimaryGroup}"/>
    <my:Property my:Name="Text" 
                 my:Value="{Binding Source=object, Path=PrimaryGroup/DisplayName}"/>
    <my:Property my:Name="TextDecoration" my:Value="none"/>
    <my:Property my:Name="HoverColor" my:Value="#0066CC"/>
  </my:Properties>
</my:Control>
```

### Documentation Link

```xml
<my:Control my:TypeName="UocHyperLink" 
            my:Name="HelpLink">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="View Documentation"/>
    <my:Property my:Name="NavigateUrl" 
                 my:Value="https://docs.example.com/identity-director"/>
    <my:Property my:Name="Target" my:Value="_blank"/>
    <my:Property my:Name="IconUrl" my:Value="layoutAssets/icons/help.png"/>
    <my:Property my:Name="IconPosition" my:Value="left"/>
    <my:Property my:Name="FontWeight" my:Value="normal"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Navigation Menu

```xml
<!-- Multiple navigation links -->
<my:Grouping my:Name="QuickLinks" my:Caption="Quick Actions">
  <my:Control my:TypeName="UocHyperLink" my:Name="EditProfile">
    <my:Properties>
      <my:Property my:Name="Text" my:Value="Edit Profile"/>
      <my:Property my:Name="ObjectReference" 
                   my:Value="{Binding Source=object, Path=ObjectID}"/>
    </my:Properties>
  </my:Control>
  
  <my:Control my:TypeName="UocHyperLink" my:Name="ViewHistory">
    <my:Properties>
      <my:Property my:Name="Text" my:Value="View History"/>
      <my:Property my:Name="NavigateUrl" 
                   my:Value="%EXP_'/history?id=' + {Binding Source=object, Path=ObjectID}_END%"/>
    </my:Properties>
  </my:Control>
  
  <my:Control my:TypeName="UocHyperLink" my:Name="Reports">
    <my:Properties>
      <my:Property my:Name="Text" my:Value="Generate Report"/>
      <my:Property my:Name="NavigateUrl" 
                   my:Value="%EXP_'/reports?user=' + {Binding Source=object, Path=AccountName}_END%"/>
      <my:Property my:Name="Target" my:Value="_blank"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Related Resources

```xml
<!-- Links to related objects -->
<my:Grouping my:Name="RelatedItems" my:Caption="Related">
  <my:Control my:TypeName="UocHyperLink" my:Name="Department">
    <my:Properties>
      <my:Property my:Name="ObjectReference" 
                   my:Value="{Binding Source=object, Path=Department}"/>
      <my:Property my:Name="Text" 
                   my:Value="{Binding Source=object, Path=Department/DisplayName}"/>
    </my:Properties>
  </my:Control>
  
  <my:Control my:TypeName="UocHyperLink" my:Name="Manager">
    <my:Properties>
      <my:Property my:Name="ObjectReference" 
                   my:Value="{Binding Source=object, Path=Manager}"/>
      <my:Property my:Name="Text" 
                   my:Value="{Binding Source=object, Path=Manager/DisplayName}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Social Media Links

```xml
<!-- Social media profile links -->
<my:Control my:TypeName="UocHyperLink" my:Name="LinkedInProfile">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="LinkedIn Profile"/>
    <my:Property my:Name="NavigateUrl" 
                 my:Value="{Binding Source=object, Path=LinkedInUrl}"/>
    <my:Property my:Name="Visible" 
                 my:Value="%EXP_{Binding Source=object, Path=LinkedInUrl} != null_END%"/>
    <my:Property my:Name="Target" my:Value="_blank"/>
    <my:Property my:Name="IconUrl" my:Value="layoutAssets/icons/linkedin.png"/>
  </my:Properties>
</my:Control>
```

### Action Links with Permissions

```xml
<!-- Administrative action links -->
<my:Control my:TypeName="UocHyperLink" 
            my:Name="DisableAccount"
            my:Visible="{Binding Source=rights, Path=AccountDisabled}">
  <my:Properties>
    <my:Property my:Name="Text" 
                 my:Value="%EXP_{Binding Source=object, Path=AccountDisabled} == true ? 
                          'Enable Account' : 'Disable Account'_END%"/>
    <my:Property my:Name="NavigateUrl" 
                 my:Value="%EXP_'/account/toggle?id=' + {Binding Source=object, Path=ObjectID}_END%"/>
    <my:Property my:Name="ConfirmMessage" 
                 my:Value="Are you sure you want to change the account status?"/>
    <my:Property my:Name="TextColor" my:Value="#CC0000"/>
    <my:Property my:Name="FontWeight" my:Value="bold"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: Link Not Clickable

**Cause**: Neither NavigateUrl nor ObjectReference is set.

**Solution**: Provide either a URL or object reference:
```xml
<my:Property my:Name="NavigateUrl" my:Value="https://example.com"/>
<!-- OR -->
<my:Property my:Name="ObjectReference" my:Value="{Binding Source=object, Path=Manager}"/>
```

### Issue: Object Reference Not Working

**Cause**: Invalid GUID or missing permissions.

**Solution**: Ensure valid reference and permissions:
```xml
<my:Property my:Name="ObjectReference" my:Value="{Binding Source=object, Path=ValidReference}"/>
<my:Property my:Name="Text" my:Value="{Binding Source=object, Path=ValidReference/DisplayName}"/>
```

### Issue: Dynamic URL Not Building

**Cause**: Expression syntax error.

**Solution**: Use proper expression wrapper:
```xml
<my:Property my:Name="NavigateUrl" 
             my:Value="%EXP_'https://example.com/user/' + {Binding Source=object, Path=ID}_END%"/>
```

### Issue: New Window Not Opening

**Cause**: Target property not set correctly.

**Solution**: Use _blank target or ShowInNewWindow:
```xml
<my:Property my:Name="Target" my:Value="_blank"/>
<!-- OR -->
<my:Property my:Name="ShowInNewWindow" my:Value="true"/>
```

## Performance Tips

1. **Cache Object References** when displaying multiple links
2. **Use Simple Expressions** for dynamic URLs
3. **Lazy Load Icons** for better initial rendering
4. **Minimize Confirmations** to reduce user friction
5. **Batch Related Links** in groupings

## Accessibility

- Keyboard navigation support (Tab/Enter)
- Screen reader compatible
- ARIA labels and roles
- Focus indicators
- Descriptive link text (avoid "click here")
- Tooltips for additional context

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ✅ Full support

## Security Considerations

1. **Validate URLs** - Prevent XSS attacks
2. **Use HTTPS** for external links
3. **Sanitize Dynamic URLs** from user input
4. **Check Permissions** for object references
5. **Log Sensitive Actions** when TrackClick enabled

## Related Controls

- [UocLabel](UocLabel) - For non-clickable text display
- [UocButton](UocButton) - For action buttons
- [UocListView](UocListView) - For lists with clickable items
- [UocIdentityPicker](UocIdentityPicker) - For selecting resources

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding bindings
- [Expressions](Expressions) - Building dynamic URLs
- [Navigation Patterns](Navigation-Patterns) - Best practices for links