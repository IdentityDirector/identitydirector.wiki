# UocRadioButtonList

The radio button list control provides single-selection from a set of mutually exclusive options. It's ideal for presenting a small number of choices where users need to see all options at once.

## Overview

The UocRadioButtonList offers:
- **Single Selection**: Only one option can be selected at a time
- **Visual Options**: All choices visible without interaction
- **Inline Layout**: Horizontal or vertical arrangement
- **Hints Support**: Tooltips for each option
- **Dynamic Options**: Load from data sources
- **Conditional Display**: Show/hide options based on logic
- **Keyboard Navigation**: Full keyboard accessibility

> **Note**: This control does not work with Boolean attributes. Use [UocSimpleRadioButton](UocSimpleRadioButton) for true/false choices.

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocRadioButtonList" |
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
| **Source** | Binding | Yes* | - | Data source for selected value |
| **Target** | Binding | Yes* | - | Data target for saving value |
| **SelectedValue** | Binding | No** | - | Combined source/target (legacy) |
| **Required** | Boolean | No | false | Makes selection mandatory |
| **ReadOnly** | Boolean | No | false | Disables editing |
| **DefaultValue** | String | No | - | Initial selection |

*Use either Source/Target OR SelectedValue
**Legacy property - prefer Source/Target

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ValuePath** | String | No | Value | Path to option value |
| **CaptionPath** | String | No | Caption | Path to display text |
| **HintPath** | String | No | Hint | Path to tooltip text |
| **Orientation** | String | No | Vertical | Layout: "Vertical" or "Horizontal" |
| **ColumnCount** | Integer | No | 1 | Number of columns for layout |
| **ShowBorder** | Boolean | No | false | Display border around options |

### Dynamic Options Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ItemSource** | Binding/String | No* | - | Dynamic options source |
| **Filter** | String/Expression | No | - | XPath filter for options |
| **SortBy** | String | No | - | Sort options by attribute |
| **SortDirection** | String | No | Ascending | Sort order |

*Required if not using static Options

## Options Element

Static options are defined using the Options element:

```xml
<my:Options>
  <my:Option my:Value="value1" my:Caption="Display Text 1" my:Hint="Tooltip 1"/>
  <my:Option my:Value="value2" my:Caption="Display Text 2" my:Hint="Tooltip 2"/>
</my:Options>
```

## Usage Examples

### Basic Radio Button List

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="Priority"
            my:Caption="Priority Level">
  <my:Options>
    <my:Option my:Value="Low" my:Caption="Low Priority" my:Hint="Response within 5 days"/>
    <my:Option my:Value="Medium" my:Caption="Medium Priority" my:Hint="Response within 2 days"/>
    <my:Option my:Value="High" my:Caption="High Priority" my:Hint="Response within 1 day"/>
    <my:Option my:Value="Critical" my:Caption="Critical" my:Hint="Immediate response"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="DefaultValue" my:Value="Medium"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Priority}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Priority}"/>
  </my:Properties>
</my:Control>
```

### Employee Status Selection

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="EmployeeStatus"
            my:Caption="{Binding Source=schema, Path=EmployeeStatus.DisplayName}"
            my:Description="{Binding Source=schema, Path=EmployeeStatus.Description}"
            my:RightsLevel="{Binding Source=rights, Path=EmployeeStatus}">
  <my:Options>
    <my:Option my:Value="Active" my:Caption="Active Employee" 
               my:Hint="Employee is currently working"/>
    <my:Option my:Value="Leave" my:Caption="On Leave" 
               my:Hint="Employee is temporarily away"/>
    <my:Option my:Value="Terminated" my:Caption="Terminated" 
               my:Hint="Employment has ended"/>
    <my:Option my:Value="Retired" my:Caption="Retired" 
               my:Hint="Employee has retired"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeStatus}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeStatus}"/>
  </my:Properties>
</my:Control>
```

### Account Type with Conditional Options

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="AccountType"
            my:Caption="Account Type">
  <my:Options>
    <my:Option my:Value="Standard" my:Caption="Standard User" 
               my:Hint="Regular user account with basic permissions"/>
    <my:Option my:Value="Admin" my:Caption="Administrator" 
               my:Hint="Full administrative privileges"/>
    <my:Option my:Value="Service" my:Caption="Service Account" 
               my:Hint="Non-interactive service account"/>
    <my:Option my:Value="Guest" my:Caption="Guest Account" 
               my:Hint="Temporary limited access"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="DefaultValue" my:Value="Standard"/>
    <!-- Admin option only for HR -->
    <my:Property my:Name="Enabled" 
                 my:Value="%EXP_{Binding Source=user, Path=Department} == 'HR' OR 
                          {Binding Source=object, Path=AccountType} != 'Admin'_END%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AccountType}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AccountType}"/>
  </my:Properties>
</my:Control>
```

### Horizontal Layout

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="Gender"
            my:Caption="Gender">
  <my:Options>
    <my:Option my:Value="M" my:Caption="Male"/>
    <my:Option my:Value="F" my:Caption="Female"/>
    <my:Option my:Value="O" my:Caption="Other"/>
    <my:Option my:Value="N" my:Caption="Prefer not to say"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Orientation" my:Value="Horizontal"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Gender}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Gender}"/>
  </my:Properties>
</my:Control>
```

### Dynamic Options from Schema

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="Department"
            my:Caption="Department">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="ItemSource" 
                 my:Value="{Binding Source=schema, Path=Department.LocalizedAllowedValues}"/>
    <my:Property my:Name="ValuePath" my:Value="Value"/>
    <my:Property my:Name="CaptionPath" my:Value="Caption"/>
    <my:Property my:Name="SortBy" my:Value="Caption"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Department}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Department}"/>
  </my:Properties>
</my:Control>
```

### Multi-Column Layout

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="Office"
            my:Caption="Office Location">
  <my:Options>
    <my:Option my:Value="NYC" my:Caption="New York"/>
    <my:Option my:Value="LON" my:Caption="London"/>
    <my:Option my:Value="TKY" my:Caption="Tokyo"/>
    <my:Option my:Value="SYD" my:Caption="Sydney"/>
    <my:Option my:Value="PAR" my:Caption="Paris"/>
    <my:Option my:Value="HKG" my:Caption="Hong Kong"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="ColumnCount" my:Value="2"/>
    <my:Property my:Name="ShowBorder" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Office}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Office}"/>
  </my:Properties>
</my:Control>
```

### Request Type with Icons

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="RequestType"
            my:Caption="Request Type">
  <my:Options>
    <my:Option my:Value="Create" my:Caption="➕ Create New Resource" 
               my:Hint="Request creation of a new resource"/>
    <my:Option my:Value="Modify" my:Caption="✏️ Modify Existing" 
               my:Hint="Request changes to existing resource"/>
    <my:Option my:Value="Delete" my:Caption="🗑️ Delete Resource" 
               my:Hint="Request deletion of resource"/>
    <my:Option my:Value="Access" my:Caption="🔑 Access Request" 
               my:Hint="Request access to restricted resource"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=RequestType}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=RequestType}"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Employment Type Selection

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="EmploymentType"
            my:Caption="Employment Type">
  <my:Options>
    <my:Option my:Value="FTE" my:Caption="Full Time Employee"/>
    <my:Option my:Value="PTE" my:Caption="Part Time Employee"/>
    <my:Option my:Value="Contractor" my:Caption="Contractor"/>
    <my:Option my:Value="Intern" my:Caption="Intern"/>
    <my:Option my:Value="Vendor" my:Caption="Vendor"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="DefaultValue" my:Value="FTE"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmploymentType}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmploymentType}"/>
  </my:Properties>
</my:Control>
```

### Approval Decision

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="ApprovalDecision"
            my:Caption="Approval Decision">
  <my:Options>
    <my:Option my:Value="Approve" my:Caption="✅ Approve Request"/>
    <my:Option my:Value="Reject" my:Caption="❌ Reject Request"/>
    <my:Option my:Value="Defer" my:Caption="⏸️ Defer Decision"/>
    <my:Option my:Value="Escalate" my:Caption="⬆️ Escalate to Manager"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Decision}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Decision}"/>
  </my:Properties>
</my:Control>
```

### Size Selection

```xml
<my:Control my:TypeName="UocRadioButtonList" 
            my:Name="VMSize"
            my:Caption="Virtual Machine Size">
  <my:Options>
    <my:Option my:Value="Small" my:Caption="Small (2 CPU, 4GB RAM)" 
               my:Hint="Suitable for development"/>
    <my:Option my:Value="Medium" my:Caption="Medium (4 CPU, 8GB RAM)" 
               my:Hint="Suitable for testing"/>
    <my:Option my:Value="Large" my:Caption="Large (8 CPU, 16GB RAM)" 
               my:Hint="Suitable for production"/>
    <my:Option my:Value="XLarge" my:Caption="Extra Large (16 CPU, 32GB RAM)" 
               my:Hint="High performance workloads"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="DefaultValue" my:Value="Small"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=VMSize}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=VMSize}"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: Options Not Displaying

**Cause**: Missing Options element or incorrect ItemSource binding.

**Solution**: Ensure either Options or ItemSource is configured:
```xml
<!-- Static options -->
<my:Options>
  <my:Option my:Value="1" my:Caption="Option 1"/>
</my:Options>
<!-- OR Dynamic options -->
<my:Property my:Name="ItemSource" my:Value="{Binding ...}"/>
```

### Issue: Cannot Use with Boolean Attribute

**Cause**: UocRadioButtonList doesn't support Boolean types.

**Solution**: Use UocSimpleRadioButton for Boolean attributes:
```xml
<!-- Use UocSimpleRadioButton for true/false -->
<my:Control my:TypeName="UocSimpleRadioButton">
```

### Issue: Selection Not Saving

**Cause**: Value mismatch between option values and attribute type.

**Solution**: Ensure option values match attribute data type:
```xml
<!-- For string attributes -->
<my:Option my:Value="Active" my:Caption="Active"/>
<!-- For numeric attributes -->
<my:Option my:Value="1" my:Caption="Level 1"/>
```

### Issue: All Options Disabled

**Cause**: Control-level Enabled property set to false.

**Solution**: Check Enabled property and expressions:
```xml
<my:Property my:Name="Enabled" my:Value="true"/>
```

## Performance Tips

1. **Limit Options** to 5-7 for best usability
2. **Use DropDownList** for more than 7 options
3. **Cache Dynamic Options** when possible
4. **Avoid Complex Expressions** in option visibility
5. **Use DefaultValue** to reduce user clicks

## Accessibility

- Full keyboard navigation support
- Screen reader compatible
- Keyboard shortcuts:
  - `Tab`: Navigate to control
  - `↑/↓`: Navigate between options
  - `Space`: Select option
  - `Home/End`: Jump to first/last option
- ARIA labels and roles
- Focus indicators

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ✅ Full support

## Related Controls

- [UocSimpleRadioButton](UocSimpleRadioButton) - For Boolean (true/false) choices
- [UocDropDownList](UocDropDownList) - For many options or space constraints
- [UocCheckBox](UocCheckBox) - For single yes/no choice
- [UocMultiSelect](UocMultiSelect) - For multiple selections

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding data bindings
- [Expressions](Expressions) - Using expressions for dynamic behavior
- [Advanced Patterns](Advanced-Patterns) - Complex selection scenarios