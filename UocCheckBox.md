# UocCheckBox

The checkbox control provides a simple boolean selection interface for true/false, yes/no, or on/off choices. It supports three states (checked, unchecked, indeterminate) and integrates seamlessly with boolean attributes.

## Overview

The UocCheckBox offers:
- **Three-State Support**: Checked, unchecked, and indeterminate (null)
- **Custom Text Display**: Separate caption and checkbox text
- **Dynamic Behavior**: Conditional visibility and enablement
- **Default Values**: Pre-selected states
- **Validation Support**: Required field validation
- **Accessibility**: Full keyboard and screen reader support

## Control Configuration

### Required Attribute
- `my:TypeName="UocCheckBox"` - Identifies this as a checkbox control

### Control-Specific Properties
For the complete list of properties available for UocCheckBox, including common properties inherited by all controls, see the [Control Properties Matrix](Control-Properties-Matrix#uoccheckbox).

### Key Properties for UocCheckBox:
- **Source/Target**: Bindings for boolean value
- **CheckedValue**: Value to store when checked (default: "true")
- **UncheckedValue**: Value to store when unchecked (default: "false")
- **Text**: Optional text displayed next to checkbox
- **IndeterminateAllowed**: Enable three-state checkbox (checked/unchecked/null)

💡 **Note**: This control works with boolean attributes. For multi-choice selection, use UocRadioButtonList or UocDropDownList.

## Usage Examples

### Basic Checkbox

```xml
<my:Control my:TypeName="UocCheckBox" 
            my:Name="IsActive"
            my:Caption="{Binding Source=schema, Path=IsActive.DisplayName}"
            my:Description="{Binding Source=schema, Path=IsActive.Description}"
            my:RightsLevel="{Binding Source=rights, Path=IsActive}">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=IsActive}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=IsActive}"/>
  </my:Properties>
</my:Control>
```

### Required Checkbox with Default Value

```xml
<my:Control my:TypeName="UocCheckBox" 
            my:Name="AcceptTerms"
            my:Caption="Terms and Conditions">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="DefaultValue" my:Value="false"/>
    <my:Property my:Name="Text" my:Value="I accept the terms and conditions"/>
    <my:Property my:Name="RequiredMessage" my:Value="You must accept the terms to continue"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AcceptedTerms}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AcceptedTerms}"/>
  </my:Properties>
</my:Control>
```

### Read-Only Status Display

```xml
<my:Control my:TypeName="UocCheckBox" 
            my:Name="EmailVerified"
            my:Caption="Email Status">
  <my:Properties>
    <my:Property my:Name="ReadOnly" my:Value="true"/>
    <my:Property my:Name="Text" my:Value="Email address has been verified"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmailVerified}"/>
  </my:Properties>
</my:Control>
```

### Checkbox with Custom Text (Using Legacy Checked Property)

```xml
<my:Control my:TypeName="UocCheckBox" 
            my:Name="GrantRight"
            my:Caption="{Binding Source=schema, Path=GrantRight.DisplayName}"
            my:Description="{Binding Source=schema, Path=GrantRight.Description}"
            my:RightsLevel="{Binding Source=rights, Path=GrantRight}">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="Grant administrative rights to this user"/>
    <my:Property my:Name="Checked" my:Value="{Binding Source=object, Path=GrantRight}"/>
  </my:Properties>
</my:Control>
```

### Conditional Checkbox with Dynamic Behavior

```xml
<my:Control my:TypeName="UocCheckBox" 
            my:Name="RequireApproval"
            my:Caption="Approval Required"
            my:Enabled="%EXP_{Binding Source=object, Path=RequestType} == 'Privileged'_END%">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="This request requires manager approval"/>
    <my:Property my:Name="DefaultValue" 
                 my:Value="%EXP_{Binding Source=object, Path=RequestType} == 'Privileged' ? 
                          'true' : 'false'_END%"/>
    <my:Property my:Name="ReadOnly" 
                 my:Value="%EXP_{Binding Source=object, Path=RequestType} == 'Privileged'_END%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=RequireApproval}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=RequireApproval}"/>
  </my:Properties>
</my:Control>
```

### Three-State Checkbox (Indeterminate Support)

```xml
<my:Control my:TypeName="UocCheckBox" 
            my:Name="InheritPermissions"
            my:Caption="Permission Inheritance">
  <my:Properties>
    <my:Property my:Name="IndeterminateAllowed" my:Value="true"/>
    <my:Property my:Name="Text" my:Value="Inherit permissions from parent (null = use default)"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=InheritPermissions}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=InheritPermissions}"/>
  </my:Properties>
</my:Control>
```

### Multiple Related Checkboxes

```xml
<my:Grouping my:Name="AccessOptions" my:Caption="Access Options">
  <!-- Email Access -->
  <my:Control my:TypeName="UocCheckBox" 
              my:Name="NeedsEmail"
              my:Caption="Email">
    <my:Properties>
      <my:Property my:Name="Text" my:Value="Provision email account"/>
      <my:Property my:Name="DefaultValue" my:Value="true"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=NeedsEmail}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=NeedsEmail}"/>
    </my:Properties>
  </my:Control>
  
  <!-- VPN Access (dependent on email) -->
  <my:Control my:TypeName="UocCheckBox" 
              my:Name="NeedsVPN"
              my:Caption="VPN"
              my:Enabled="%EXP_{Binding Source=object, Path=NeedsEmail} == true_END%">
    <my:Properties>
      <my:Property my:Name="Text" my:Value="Enable VPN access"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=NeedsVPN}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=NeedsVPN}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Remote Desktop (dependent on VPN) -->
  <my:Control my:TypeName="UocCheckBox" 
              my:Name="NeedsRDP"
              my:Caption="Remote Desktop"
              my:Enabled="%EXP_{Binding Source=object, Path=NeedsVPN} == true_END%">
    <my:Properties>
      <my:Property my:Name="Text" my:Value="Allow remote desktop connections"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=NeedsRDP}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=NeedsRDP}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

## Common Patterns

### Feature Toggles

```xml
<!-- Feature enable/disable pattern -->
<my:Control my:TypeName="UocCheckBox" 
            my:Name="EnableFeature"
            my:Caption="Advanced Features">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="Enable advanced features (requires admin approval)"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AdvancedFeaturesEnabled}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AdvancedFeaturesEnabled}"/>
  </my:Properties>
</my:Control>
```

### Consent Management

```xml
<!-- GDPR consent pattern -->
<my:Control my:TypeName="UocCheckBox" 
            my:Name="DataConsent"
            my:Caption="Data Processing Consent">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Text" 
                 my:Value="I consent to the processing of my personal data as described in the privacy policy"/>
    <my:Property my:Name="RequiredMessage" 
                 my:Value="Data processing consent is required to proceed"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DataConsentGiven}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=DataConsentGiven}"/>
  </my:Properties>
</my:Control>
```

### Notification Preferences

```xml
<!-- Email notification preferences -->
<my:Grouping my:Name="Notifications" my:Caption="Email Notifications">
  <my:Control my:TypeName="UocCheckBox" my:Name="NotifyOnChange">
    <my:Properties>
      <my:Property my:Name="Text" my:Value="Send email on profile changes"/>
      <my:Property my:Name="DefaultValue" my:Value="true"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=NotifyOnChange}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=NotifyOnChange}"/>
    </my:Properties>
  </my:Control>
  
  <my:Control my:TypeName="UocCheckBox" my:Name="NotifyOnApproval">
    <my:Properties>
      <my:Property my:Name="Text" my:Value="Send email when approval is required"/>
      <my:Property my:Name="DefaultValue" my:Value="true"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=NotifyOnApproval}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=NotifyOnApproval}"/>
    </my:Properties>
  </my:Control>
  
  <my:Control my:TypeName="UocCheckBox" my:Name="WeeklyDigest">
    <my:Properties>
      <my:Property my:Name="Text" my:Value="Receive weekly activity digest"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=WeeklyDigest}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=WeeklyDigest}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Security Options

```xml
<!-- Security settings pattern -->
<my:Control my:TypeName="UocCheckBox" 
            my:Name="EnforceMFA"
            my:Caption="Multi-Factor Authentication">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="Require MFA for this account"/>
    <my:Property my:Name="DefaultValue" 
                 my:Value="%EXP_{Binding Source=object, Path=IsPrivileged} == true ? 
                          'true' : 'false'_END%"/>
    <my:Property my:Name="ReadOnly" 
                 my:Value="%EXP_{Binding Source=object, Path=IsPrivileged} == true_END%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=MFARequired}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=MFARequired}"/>
  </my:Properties>
</my:Control>
```

## Visual States

The checkbox control supports three visual states:

| State | Visual | Value | Description |
|-------|--------|-------|-------------|
| **Checked** | ☑ | true | Selected/enabled state |
| **Unchecked** | ☐ | false | Deselected/disabled state |
| **Indeterminate** | ☑ (grayed) | null | Unknown or partially selected state |

### Screenshots

**Checked State (true)**
![Checked state](https://github.com/manuelkirsch/identitydirector/assets/14841731/343862fd-1b6a-4c2a-a61b-1030b95b3901)

**Unchecked State (false)**
![Unchecked state](https://github.com/manuelkirsch/identitydirector/assets/14841731/af7bf4cf-e556-4f54-ad15-67a2d97d9c10)

**Indeterminate State (null)**
![Indeterminate state](https://github.com/manuelkirsch/identitydirector/assets/14841731/2946b908-e9f6-4b65-8749-dc8b926edc6b)

**Required Field Indicator**
![Required checkbox](https://github.com/manuelkirsch/identitydirector/assets/14841731/4369eda7-b3b1-4a48-8f31-7baebd5853b9)

**Read-Only State**
![Read-only checkbox](https://github.com/manuelkirsch/identitydirector/assets/14841731/4440486b-d12a-41a6-b3c4-0fd84716b067)

**Custom Text Display**
![Custom text](https://github.com/manuelkirsch/identitydirector/assets/14841731/bfb7688f-2478-46b6-80a9-4acb8db6efdc)

## Troubleshooting

### Issue: Checkbox Always Appears Unchecked

**Cause**: Binding to non-boolean attribute or value format mismatch.

**Solution**: Ensure the bound attribute is boolean type:
```xml
<!-- Correct for boolean attributes -->
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=IsActive}"/>
<!-- For string attributes, use CheckedValue/UncheckedValue -->
<my:Property my:Name="CheckedValue" my:Value="Yes"/>
<my:Property my:Name="UncheckedValue" my:Value="No"/>
```

### Issue: Required Validation Not Working

**Cause**: Required property not properly set or validation not triggered.

**Solution**: Set both Required and RequiredMessage:
```xml
<my:Property my:Name="Required" my:Value="true"/>
<my:Property my:Name="RequiredMessage" my:Value="This field is required"/>
```

### Issue: Text Not Displaying

**Cause**: Text property not set or caption overriding.

**Solution**: Explicitly set the Text property:
```xml
<my:Property my:Name="Text" my:Value="Your custom text here"/>
```

### Issue: Checkbox Not Saving Value

**Cause**: Using both Checked and Source/Target properties.

**Solution**: Use either Checked OR Source/Target, not both:
```xml
<!-- Option 1: Modern approach -->
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Field}"/>
<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Field}"/>
<!-- Option 2: Legacy approach -->
<my:Property my:Name="Checked" my:Value="{Binding Source=object, Path=Field}"/>
```

## Performance Tips

1. **Use DefaultValue** for common selections to reduce clicks
2. **Group Related Checkboxes** in a single panel for better performance
3. **Avoid Complex Expressions** in Enabled/Visible properties
4. **Use ReadOnly** instead of Enabled="false" for display-only values
5. **Minimize Conditional Logic** in checkbox groups

## Accessibility

- Full keyboard support (Space to toggle)
- Screen reader compatible with ARIA attributes
- Keyboard shortcuts:
  - `Tab`: Navigate to checkbox
  - `Space`: Toggle checked state
  - `Enter`: Submit form (when in form context)
- High contrast mode support
- Focus indicators for keyboard navigation

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ✅ Full support

## Related Controls

- [UocRadioButtonList](UocRadioButtonList) - For single selection from multiple options
- [UocSimpleRadioButton](UocSimpleRadioButton) - For grouped radio buttons
- [UocDropDownList](UocDropDownList) - For yes/no selections with more options
- [UocSlider](UocSlider) - For on/off toggle with visual feedback

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding data bindings
- [Expressions](Expressions) - Using expressions for dynamic behavior
- [Advanced Patterns](Advanced-Patterns) - Complex checkbox scenarios