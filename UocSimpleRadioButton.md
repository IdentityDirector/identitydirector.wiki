# UocSimpleRadioButton

The simple radio button control provides a two-option selection interface for Boolean attributes. Unlike a checkbox that represents on/off states, this control presents two labeled radio buttons side-by-side, making both options explicit and clear to users.

## Overview

The UocSimpleRadioButton offers:
- **Boolean Selection**: True/false choice with clear labels
- **Custom Labels**: Define text for both true and false states
- **Side-by-Side Layout**: Both options visible simultaneously
- **Radio Button UI**: Familiar selection interface
- **Validation Support**: Required field enforcement
- **Binding Support**: Two-way data binding for Boolean attributes
- **Accessibility**: Full keyboard and screen reader support

> **Note**: This control is specifically for Boolean attributes. For multiple choices, use [UocRadioButtonList](UocRadioButtonList).

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocSimpleRadioButton" |
| my:Name | No | String | - | Unique identifier for the control |
| my:Caption | No | String/Binding | - | Display label for the control |
| my:Description | No | String/Binding | - | Tooltip text |
| my:RightsLevel | No | Binding | - | Permission level required |
| my:Visible | No | Boolean/Expression | true | Control visibility |
| my:Enabled | No | Boolean/Expression | true | Control enabled state |

## Properties

### Core Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **SelectedItem** | Binding | Yes* | - | Two-way binding for Boolean value |
| **Source** | Binding | No* | - | Data source (alternative to SelectedItem) |
| **Target** | Binding | No* | - | Data target (alternative to SelectedItem) |
| **Required** | Boolean | No | false | Makes selection mandatory |
| **ReadOnly** | Boolean | No | false | Disables editing |
| **DefaultValue** | Boolean | No | false | Initial selection |

*Use either SelectedItem OR Source/Target

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **TrueText** | String | Yes | "True" | Label for true option |
| **FalseText** | String | Yes | "False" | Label for false option |
| **Orientation** | String | No | Horizontal | Layout direction |
| **TrueFirst** | Boolean | No | true | Show true option first |
| **ShowIcons** | Boolean | No | false | Display icons with labels |

## Usage Examples

### Basic Yes/No Selection

```xml
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="IsActive"
            my:Caption="Account Status">
  <my:Properties>
    <my:Property my:Name="TrueText" my:Value="Active"/>
    <my:Property my:Name="FalseText" my:Value="Inactive"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=IsActive, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

### Enable/Disable Feature

```xml
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="FeatureEnabled"
            my:Caption="{Binding Source=schema, Path=EmailNotifications.DisplayName}"
            my:Description="{Binding Source=schema, Path=EmailNotifications.Description}"
            my:RightsLevel="{Binding Source=rights, Path=EmailNotifications}">
  <my:Properties>
    <my:Property my:Name="Required" 
                 my:Value="{Binding Source=schema, Path=EmailNotifications.Required}"/>
    <my:Property my:Name="TrueText" my:Value="Enabled"/>
    <my:Property my:Name="FalseText" my:Value="Disabled"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=EmailNotifications, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

### Approval Decision

```xml
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="ApprovalDecision"
            my:Caption="Approval Decision">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="TrueText" my:Value="Approve"/>
    <my:Property my:Name="FalseText" my:Value="Reject"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=IsApproved, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

### Account Type Selection

```xml
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="AccountType"
            my:Caption="Account Type">
  <my:Properties>
    <my:Property my:Name="TrueText" my:Value="Administrator"/>
    <my:Property my:Name="FalseText" my:Value="Standard User"/>
    <my:Property my:Name="DefaultValue" my:Value="false"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=IsAdmin, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

### Gender Selection

```xml
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="Gender"
            my:Caption="Gender">
  <my:Properties>
    <my:Property my:Name="TrueText" my:Value="Male"/>
    <my:Property my:Name="FalseText" my:Value="Female"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=IsMale, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

### Subscription Status

```xml
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="Newsletter"
            my:Caption="Newsletter Subscription">
  <my:Properties>
    <my:Property my:Name="TrueText" my:Value="Subscribe"/>
    <my:Property my:Name="FalseText" my:Value="Unsubscribe"/>
    <my:Property my:Name="DefaultValue" my:Value="true"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=SubscribeToNewsletter, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

### Visibility Toggle

```xml
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="ProfileVisibility"
            my:Caption="Profile Visibility">
  <my:Properties>
    <my:Property my:Name="TrueText" my:Value="Public"/>
    <my:Property my:Name="FalseText" my:Value="Private"/>
    <my:Property my:Name="ShowIcons" my:Value="true"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=IsPublicProfile, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

### Employee Status

```xml
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="EmploymentStatus"
            my:Caption="Employment Status">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="TrueText" my:Value="Full-Time"/>
    <my:Property my:Name="FalseText" my:Value="Part-Time"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=IsFullTime, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Feature Toggles

```xml
<!-- Feature enable/disable pattern -->
<my:Grouping my:Name="Features" my:Caption="Feature Settings">
  <my:Control my:TypeName="UocSimpleRadioButton" my:Name="AutoSave">
    <my:Properties>
      <my:Property my:Name="TrueText" my:Value="On"/>
      <my:Property my:Name="FalseText" my:Value="Off"/>
      <my:Property my:Name="SelectedItem" 
                   my:Value="{Binding Source=object, Path=AutoSaveEnabled, Mode=TwoWay}"/>
    </my:Properties>
  </my:Control>
  
  <my:Control my:TypeName="UocSimpleRadioButton" my:Name="Notifications">
    <my:Properties>
      <my:Property my:Name="TrueText" my:Value="On"/>
      <my:Property my:Name="FalseText" my:Value="Off"/>
      <my:Property my:Name="SelectedItem" 
                   my:Value="{Binding Source=object, Path=NotificationsEnabled, Mode=TwoWay}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Access Control

```xml
<!-- Permission settings -->
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="AccessLevel"
            my:Caption="Resource Access">
  <my:Properties>
    <my:Property my:Name="TrueText" my:Value="Grant Access"/>
    <my:Property my:Name="FalseText" my:Value="Deny Access"/>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=HasAccess, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

### Conditional Display

```xml
<!-- Show/hide based on selection -->
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="ShowAdvanced"
            my:Caption="Settings Mode">
  <my:Properties>
    <my:Property my:Name="TrueText" my:Value="Advanced"/>
    <my:Property my:Name="FalseText" my:Value="Basic"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=ShowAdvancedOptions, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>

<!-- Advanced options group, visible when Advanced selected -->
<my:Grouping my:Name="AdvancedOptions" 
             my:Visible="{Binding Source=object, Path=ShowAdvancedOptions}">
  <!-- Advanced controls here -->
</my:Grouping>
```

### Compliance Check

```xml
<!-- Compliance verification -->
<my:Control my:TypeName="UocSimpleRadioButton" 
            my:Name="ComplianceStatus"
            my:Caption="Compliance Verification">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="TrueText" my:Value="Compliant"/>
    <my:Property my:Name="FalseText" my:Value="Non-Compliant"/>
    <my:Property my:Name="SelectedItem" 
                 my:Value="{Binding Source=object, Path=IsCompliant, Mode=TwoWay}"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: Only One Option Visible

**Cause**: Control type confusion with UocCheckBox.

**Solution**: Ensure TypeName is UocSimpleRadioButton:
```xml
<my:Control my:TypeName="UocSimpleRadioButton">
```

### Issue: Selection Not Saving

**Cause**: Missing Mode=TwoWay in binding.

**Solution**: Add two-way binding mode:
```xml
<my:Property my:Name="SelectedItem" 
             my:Value="{Binding Source=object, Path=BooleanAttribute, Mode=TwoWay}"/>
```

### Issue: Wrong Data Type

**Cause**: Attribute is not Boolean type.

**Solution**: Ensure attribute is Boolean or use UocRadioButtonList for other types:
```xml
<!-- For non-Boolean attributes, use UocRadioButtonList -->
<my:Control my:TypeName="UocRadioButtonList">
```

### Issue: Labels Not Showing

**Cause**: TrueText and FalseText not set.

**Solution**: Provide both labels:
```xml
<my:Property my:Name="TrueText" my:Value="Yes"/>
<my:Property my:Name="FalseText" my:Value="No"/>
```

## Performance Tips

1. **Use Simple Labels** - Avoid long text
2. **Cache Bindings** - For frequently accessed values
3. **Minimize Expressions** - In visibility conditions
4. **Group Related Options** - For better organization
5. **Set Defaults** - Reduce user actions

## Accessibility

- Full keyboard navigation:
  - `Tab`: Focus control
  - `←/→`: Select option
  - `Space`: Select focused option
- Screen reader support
- ARIA labels and roles
- Clear visual focus indicators
- Descriptive labels for both states

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ✅ Full support

## Best Practices

1. **Use Clear Labels** - Make options unambiguous
2. **Consider Order** - Put expected/positive option first
3. **Provide Defaults** - When appropriate
4. **Group Related Toggles** - For better UX
5. **Add Descriptions** - For complex choices
6. **Validate Required** - Ensure selection when critical

## Related Controls

- [UocCheckBox](UocCheckBox) - For single on/off state
- [UocRadioButtonList](UocRadioButtonList) - For multiple choices
- [UocDropDownList](UocDropDownList) - For many options
- [UocToggleSwitch](UocToggleSwitch) - Modern toggle UI

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding bindings
- [Boolean Attributes](Boolean-Attributes) - Working with Boolean data
- [Form Validation](Form-Validation) - Required field handling