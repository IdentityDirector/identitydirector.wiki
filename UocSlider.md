# UocSlider

The slider control provides an interactive way to select numeric values within a defined range. It offers visual feedback and precise control for setting values like percentages, quotas, priorities, or any other numeric configuration.

## Overview

The UocSlider offers:
- **Visual Selection**: Drag handle to select values
- **Range Definition**: Set minimum and maximum bounds
- **Step Control**: Define increment/decrement values
- **Value Display**: Show current value with optional suffix
- **Keyboard Support**: Arrow keys for fine control
- **Tick Marks**: Optional markers for specific values
- **Live Preview**: Real-time value updates

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocSlider" |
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
| **Source** | Binding | Yes | - | Data source for the value |
| **Target** | Binding | Yes | - | Data target for saving value |
| **MinValue** | Integer | Yes | 0 | Minimum allowed value |
| **MaxValue** | Integer | Yes | 100 | Maximum allowed value |
| **StepSize** | Integer | No | 1 | Increment/decrement step |
| **DefaultValue** | Integer | No | MinValue | Initial value if none set |
| **Required** | Boolean | No | false | Makes selection mandatory |
| **ReadOnly** | Boolean | No | false | Disables interaction |

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **Postfix** | String | No | - | Text appended to value (e.g., "MB", "%") |
| **Prefix** | String | No | - | Text prepended to value (e.g., "$") |
| **ShowValue** | Boolean | No | true | Display current value |
| **ShowTicks** | Boolean | No | false | Show tick marks |
| **TickInterval** | Integer | No | - | Spacing between tick marks |
| **ShowLabels** | Boolean | No | false | Show min/max labels |
| **Orientation** | String | No | horizontal | Slider orientation |

### Behavior Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **LiveUpdate** | Boolean | No | true | Update value while dragging |
| **ShowTooltip** | Boolean | No | true | Show value tooltip on hover |
| **ColorRanges** | String | No | - | Color coding for value ranges |
| **SnapToTicks** | Boolean | No | false | Snap to tick positions |

## Usage Examples

### Basic Slider

```xml
<my:Control my:TypeName="UocSlider" 
            my:Name="PriorityLevel"
            my:Caption="Priority">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Priority}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Priority}"/>
    <my:Property my:Name="MinValue" my:Value="1"/>
    <my:Property my:Name="MaxValue" my:Value="10"/>
    <my:Property my:Name="StepSize" my:Value="1"/>
  </my:Properties>
</my:Control>
```

### Mailbox Quota Slider

```xml
<my:Control my:TypeName="UocSlider" 
            my:Name="MailboxQuota"
            my:Caption="Mailbox Quota"
            my:Description="Set the mailbox size limit">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=MailboxQuota}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=MailboxQuota}"/>
    <my:Property my:Name="MinValue" my:Value="100"/>
    <my:Property my:Name="MaxValue" my:Value="5000"/>
    <my:Property my:Name="StepSize" my:Value="100"/>
    <my:Property my:Name="Postfix" my:Value=" MB"/>
    <my:Property my:Name="ShowTicks" my:Value="true"/>
    <my:Property my:Name="TickInterval" my:Value="500"/>
  </my:Properties>
</my:Control>
```

### Percentage Slider

```xml
<my:Control my:TypeName="UocSlider" 
            my:Name="CompletionPercentage"
            my:Caption="Completion">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=PercentComplete}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=PercentComplete}"/>
    <my:Property my:Name="MinValue" my:Value="0"/>
    <my:Property my:Name="MaxValue" my:Value="100"/>
    <my:Property my:Name="StepSize" my:Value="5"/>
    <my:Property my:Name="Postfix" my:Value="%"/>
    <my:Property my:Name="ShowLabels" my:Value="true"/>
    <my:Property my:Name="ColorRanges" my:Value="0-33:red,34-66:yellow,67-100:green"/>
  </my:Properties>
</my:Control>
```

### Budget Allocation

```xml
<my:Control my:TypeName="UocSlider" 
            my:Name="BudgetAmount"
            my:Caption="Annual Budget">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Budget}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Budget}"/>
    <my:Property my:Name="MinValue" my:Value="1000"/>
    <my:Property my:Name="MaxValue" my:Value="100000"/>
    <my:Property my:Name="StepSize" my:Value="1000"/>
    <my:Property my:Name="Prefix" my:Value="$"/>
    <my:Property my:Name="ShowTicks" my:Value="true"/>
    <my:Property my:Name="TickInterval" my:Value="10000"/>
    <my:Property my:Name="ShowLabels" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Password Age Policy

```xml
<my:Control my:TypeName="UocSlider" 
            my:Name="PasswordExpiry"
            my:Caption="Password Expires After">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=PasswordExpiryDays}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=PasswordExpiryDays}"/>
    <my:Property my:Name="MinValue" my:Value="30"/>
    <my:Property my:Name="MaxValue" my:Value="365"/>
    <my:Property my:Name="StepSize" my:Value="15"/>
    <my:Property my:Name="Postfix" my:Value=" days"/>
    <my:Property my:Name="DefaultValue" my:Value="90"/>
    <my:Property my:Name="ShowTooltip" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### CPU Allocation

```xml
<my:Control my:TypeName="UocSlider" 
            my:Name="CPUCores"
            my:Caption="CPU Cores">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AllocatedCPUs}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AllocatedCPUs}"/>
    <my:Property my:Name="MinValue" my:Value="1"/>
    <my:Property my:Name="MaxValue" my:Value="16"/>
    <my:Property my:Name="StepSize" my:Value="1"/>
    <my:Property my:Name="ShowTicks" my:Value="true"/>
    <my:Property my:Name="TickInterval" my:Value="2"/>
    <my:Property my:Name="SnapToTicks" my:Value="true"/>
    <my:Property my:Name="ShowLabels" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Volume Control

```xml
<my:Control my:TypeName="UocSlider" 
            my:Name="NotificationVolume"
            my:Caption="Notification Volume">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Volume}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Volume}"/>
    <my:Property my:Name="MinValue" my:Value="0"/>
    <my:Property my:Name="MaxValue" my:Value="100"/>
    <my:Property my:Name="StepSize" my:Value="10"/>
    <my:Property my:Name="Postfix" my:Value="%"/>
    <my:Property my:Name="ShowValue" my:Value="true"/>
    <my:Property my:Name="LiveUpdate" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Approval Threshold

```xml
<my:Control my:TypeName="UocSlider" 
            my:Name="ApprovalThreshold"
            my:Caption="Auto-Approval Threshold"
            my:Description="Requests below this amount are auto-approved">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AutoApprovalLimit}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AutoApprovalLimit}"/>
    <my:Property my:Name="MinValue" my:Value="0"/>
    <my:Property my:Name="MaxValue" my:Value="10000"/>
    <my:Property my:Name="StepSize" my:Value="500"/>
    <my:Property my:Name="Prefix" my:Value="$"/>
    <my:Property my:Name="ShowTicks" my:Value="true"/>
    <my:Property my:Name="TickInterval" my:Value="2000"/>
    <my:Property my:Name="ColorRanges" my:Value="0-2000:green,2001-5000:yellow,5001-10000:red"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Quota Management

```xml
<!-- Storage quota with visual indicators -->
<my:Control my:TypeName="UocSlider" 
            my:Name="StorageQuota"
            my:Caption="Storage Allocation">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=StorageGB}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=StorageGB}"/>
    <my:Property my:Name="MinValue" my:Value="10"/>
    <my:Property my:Name="MaxValue" my:Value="1000"/>
    <my:Property my:Name="StepSize" my:Value="10"/>
    <my:Property my:Name="Postfix" my:Value=" GB"/>
    <my:Property my:Name="ShowTicks" my:Value="true"/>
    <my:Property my:Name="TickInterval" my:Value="100"/>
    <my:Property my:Name="ShowLabels" my:Value="true"/>
    <my:Property my:Name="ColorRanges" my:Value="10-100:green,101-500:yellow,501-1000:orange"/>
  </my:Properties>
</my:Control>
```

### Time Duration

```xml
<!-- Session timeout configuration -->
<my:Control my:TypeName="UocSlider" 
            my:Name="SessionTimeout"
            my:Caption="Session Timeout">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=TimeoutMinutes}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=TimeoutMinutes}"/>
    <my:Property my:Name="MinValue" my:Value="5"/>
    <my:Property my:Name="MaxValue" my:Value="120"/>
    <my:Property my:Name="StepSize" my:Value="5"/>
    <my:Property my:Name="Postfix" my:Value=" minutes"/>
    <my:Property my:Name="DefaultValue" my:Value="30"/>
    <my:Property my:Name="ShowTicks" my:Value="true"/>
    <my:Property my:Name="TickInterval" my:Value="15"/>
  </my:Properties>
</my:Control>
```

### Performance Settings

```xml
<!-- Performance tuning slider -->
<my:Control my:TypeName="UocSlider" 
            my:Name="PerformanceLevel"
            my:Caption="Performance Mode">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=PerformanceLevel}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=PerformanceLevel}"/>
    <my:Property my:Name="MinValue" my:Value="1"/>
    <my:Property my:Name="MaxValue" my:Value="5"/>
    <my:Property my:Name="StepSize" my:Value="1"/>
    <my:Property my:Name="ShowTicks" my:Value="true"/>
    <my:Property my:Name="SnapToTicks" my:Value="true"/>
    <my:Property my:Name="ShowLabels" my:Value="true"/>
    <!-- Custom labels via expression -->
    <my:Property my:Name="ShowTooltip" my:Value="true"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: Slider Not Moving

**Cause**: MinValue equals MaxValue or ReadOnly is true.

**Solution**: Ensure proper range and permissions:
```xml
<my:Property my:Name="MinValue" my:Value="0"/>
<my:Property my:Name="MaxValue" my:Value="100"/>
<my:Property my:Name="ReadOnly" my:Value="false"/>
```

### Issue: Value Not Saving

**Cause**: Target binding not configured.

**Solution**: Add Target property:
```xml
<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AttributeName}"/>
```

### Issue: Incorrect Step Behavior

**Cause**: StepSize doesn't divide evenly into range.

**Solution**: Use appropriate step size:
```xml
<!-- For range 0-100, use steps like 1, 5, 10, 20, 25 -->
<my:Property my:Name="StepSize" my:Value="10"/>
```

### Issue: Postfix/Prefix Not Showing

**Cause**: ShowValue property set to false.

**Solution**: Enable value display:
```xml
<my:Property my:Name="ShowValue" my:Value="true"/>
<my:Property my:Name="Postfix" my:Value=" MB"/>
```

## Performance Tips

1. **Limit Tick Marks** for large ranges
2. **Use StepSize** appropriately for range
3. **Disable LiveUpdate** for heavy operations
4. **Cache Color Ranges** calculations
5. **Optimize Expressions** in tooltips

## Accessibility

- Full keyboard support:
  - `Tab`: Focus control
  - `←/→`: Decrease/increase by step
  - `Home/End`: Jump to min/max
  - `Page Up/Down`: Large increments
- Screen reader announces values
- ARIA attributes for range
- High contrast mode support
- Focus indicators

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality)

## Best Practices

1. **Choose Appropriate Ranges** - Not too wide, not too narrow
2. **Use Meaningful Steps** - Match user expectations
3. **Provide Visual Feedback** - Ticks, labels, colors
4. **Include Units** - Use prefix/postfix for clarity
5. **Set Sensible Defaults** - Common or safe values
6. **Consider Touch** - Ensure handle is large enough

## Related Controls

- [UocNumericBox](UocNumericBox) - For precise numeric input
- [UocRadioButtonList](UocRadioButtonList) - For discrete choices
- [UocDropDownList](UocDropDownList) - For non-numeric selections
- [UocSpinner](UocSpinner) - For increment/decrement control

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding bindings
- [Advanced Patterns](Advanced-Patterns) - Complex slider scenarios
- [Accessibility Guide](Accessibility-Guide) - Keyboard navigation details