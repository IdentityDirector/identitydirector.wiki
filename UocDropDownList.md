# UocDropDownList

The dropdown list control provides a single-selection interface from a predefined list of options. It supports both static options and dynamic data sources, making it versatile for various selection scenarios.

## Overview

The UocDropDownList offers:
- **Static Options**: Define fixed choices directly in XML
- **Dynamic Options**: Load options from data sources or attributes
- **Cascading Dropdowns**: Filter options based on other field values
- **Rich Display**: Show captions, values, and hints
- **Validation Support**: Required field and custom validation

## Control Configuration

### Required Attribute
- `my:TypeName="UocDropDownList"` - Identifies this as a dropdown list control

### Control-Specific Properties
For the complete list of properties available for UocDropDownList, including common properties inherited by all controls, see the [Control Properties Matrix](Control-Properties-Matrix#uocdropdownlist).

### Key Properties for UocDropDownList:
- **Source/Target**: Bindings for selected value
- **ItemSource**: Dynamic options from data source
- **ValuePath/CaptionPath**: Paths for dynamic option values and display text
- **Options**: Static option definitions (see examples below)
- **SortDirection**: Sort order for options
- **EmptyValue**: Value when nothing selected

💡 **Note**: Use either static `<my:Options>` elements OR dynamic `ItemSource` property, not both.

## Usage Examples

### Basic Static Options

```xml
<my:Control my:TypeName="UocDropDownList" 
            my:Name="Department"
            my:Caption="{Binding Source=schema, Path=Department.DisplayName}"
            my:RightsLevel="{Binding Source=rights, Path=Department}">
  <my:Options>
    <my:Option my:Caption="Sales" my:Value="Sales"/>
    <my:Option my:Caption="Marketing" my:Value="Marketing"/>
    <my:Option my:Caption="Engineering" my:Value="Engineering"/>
    <my:Option my:Caption="Human Resources" my:Value="HR"/>
    <my:Option my:Caption="Finance" my:Value="Finance"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Department}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Department}"/>
  </my:Properties>
</my:Control>
```

### Dynamic Options from Schema

```xml
<my:Control my:TypeName="UocDropDownList" 
            my:Name="Country"
            my:Caption="Country">
  <my:Properties>
    <!-- Load allowed values from schema -->
    <my:Property my:Name="ItemSource" 
                 my:Value="{Binding Source=schema, Path=Country.LocalizedAllowedValues}"/>
    <my:Property my:Name="ValuePath" my:Value="Value"/>
    <my:Property my:Name="CaptionPath" my:Value="Caption"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Country}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Country}"/>
  </my:Properties>
</my:Control>
```

### Cascading Dropdown (Dependent on Another Field)

```xml
<!-- First dropdown: Select Company -->
<my:Control my:TypeName="UocDropDownList" 
            my:Name="Company"
            my:Caption="Company">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="ItemSource" my:Value="/Company"/>
    <my:Property my:Name="ValuePath" my:Value="ObjectID"/>
    <my:Property my:Name="CaptionPath" my:Value="DisplayName"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=CompanyRef}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=CompanyRef}"/>
  </my:Properties>
</my:Control>

<!-- Second dropdown: Locations filtered by selected Company -->
<my:Control my:TypeName="UocDropDownList" 
            my:Name="Location"
            my:Caption="Location"
            my:Visible="%EXP_{Binding Source=object, Path=CompanyRef} != null_END%">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="ItemSource" my:Value="Custom"/>
    <my:Property my:Name="ValuePath" my:Value="ObjectID"/>
    <my:Property my:Name="CaptionPath" my:Value="DisplayName"/>
    <my:Property my:Name="HintPath" my:Value="Address"/>
    <!-- Dynamic filter based on selected company -->
    <my:Property my:Name="Filter" 
                 my:Value="%EXP_MUSTAPPLY_'/Location[Company=&quot;' + 
                          {Binding Source=object, Path=CompanyRef} + '&quot;]'_END%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Location}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Location}"/>
  </my:Properties>
</my:Control>
```

### Options with Hints

```xml
<my:Control my:TypeName="UocDropDownList" 
            my:Name="Priority"
            my:Caption="Priority Level">
  <my:Options>
    <my:Option my:Caption="Low" my:Value="1" my:Hint="Response within 5 days"/>
    <my:Option my:Caption="Medium" my:Value="2" my:Hint="Response within 2 days"/>
    <my:Option my:Caption="High" my:Value="3" my:Hint="Response within 1 day"/>
    <my:Option my:Caption="Critical" my:Value="4" my:Hint="Immediate response required"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="DefaultValue" my:Value="2"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Priority}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Priority}"/>
  </my:Properties>
</my:Control>
```

### Multi-Level Cascading

```xml
<!-- Level 1: Region -->
<my:Control my:TypeName="UocDropDownList" 
            my:Name="Region"
            my:Caption="Region">
  <my:Options>
    <my:Option my:Caption="North America" my:Value="NA"/>
    <my:Option my:Caption="Europe" my:Value="EU"/>
    <my:Option my:Caption="Asia Pacific" my:Value="APAC"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Region}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Region}"/>
  </my:Properties>
</my:Control>

<!-- Level 2: Country (filtered by Region) -->
<my:Control my:TypeName="UocDropDownList" 
            my:Name="Country"
            my:Caption="Country"
            my:Enabled="%EXP_{Binding Source=object, Path=Region} != null_END%">
  <my:Properties>
    <my:Property my:Name="ItemSource" 
                 my:Value="%EXP_'/Country[Region=&quot;' + 
                          {Binding Source=object, Path=Region} + '&quot;]'_END%"/>
    <my:Property my:Name="ValuePath" my:Value="Code"/>
    <my:Property my:Name="CaptionPath" my:Value="Name"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Country}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Country}"/>
  </my:Properties>
</my:Control>

<!-- Level 3: City (filtered by Country) -->
<my:Control my:TypeName="UocDropDownList" 
            my:Name="City"
            my:Caption="City"
            my:Enabled="%EXP_{Binding Source=object, Path=Country} != null_END%">
  <my:Properties>
    <my:Property my:Name="ItemSource" 
                 my:Value="%EXP_'/City[Country=&quot;' + 
                          {Binding Source=object, Path=Country} + '&quot;]'_END%"/>
    <my:Property my:Name="ValuePath" my:Value="Name"/>
    <my:Property my:Name="CaptionPath" my:Value="Name"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=City}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=City}"/>
  </my:Properties>
</my:Control>
```

### Dynamic Options from Reference Attribute

```xml
<!-- Load options from a reference attribute's multi-value field -->
<my:Control my:TypeName="UocDropDownList" 
            my:Name="Service"
            my:Caption="Service"
            my:Visible="%EXP_{Binding Source=object, Path=ServiceGroup} != null_END%">
  <my:Properties>
    <!-- Load services from selected ServiceGroup -->
    <my:Property my:Name="ItemSource" 
                 my:Value="{Binding Source=object, Path=ServiceGroup/AvailableServices}"/>
    <my:Property my:Name="ValuePath" my:Value="ObjectID"/>
    <my:Property my:Name="CaptionPath" my:Value="DisplayName"/>
    <my:Property my:Name="HintPath" my:Value="ServiceCode"/>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Service}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Service}"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Employee Type Selection

```xml
<my:Control my:TypeName="UocDropDownList" 
            my:Name="EmployeeType"
            my:Caption="Employment Type">
  <my:Options>
    <my:Option my:Caption="Full Time Employee" my:Value="FTE"/>
    <my:Option my:Caption="Part Time Employee" my:Value="PTE"/>
    <my:Option my:Caption="Contractor" my:Value="Contractor"/>
    <my:Option my:Caption="Intern" my:Value="Intern"/>
    <my:Option my:Caption="Vendor" my:Value="Vendor"/>
  </my:Options>
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="DefaultValue" my:Value="FTE"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeType}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeType}"/>
  </my:Properties>
</my:Control>
```

### Status Selection with Conditional Logic

```xml
<my:Control my:TypeName="UocDropDownList" 
            my:Name="Status"
            my:Caption="Status">
  <my:Options>
    <my:Option my:Caption="Active" my:Value="Active"/>
    <my:Option my:Caption="Inactive" my:Value="Inactive"/>
    <my:Option my:Caption="Suspended" my:Value="Suspended"/>
    <my:Option my:Caption="Terminated" my:Value="Terminated"/>
  </my:Options>
  <my:Properties>
    <!-- Only allow certain statuses based on user role -->
    <my:Property my:Name="Enabled" 
                 my:Value="%EXP_{Binding Source=user, Path=IsAdmin} == true OR 
                          {Binding Source=user, Path=Department} == 'HR'_END%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Status}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Status}"/>
  </my:Properties>
</my:Control>
```

### Time Zone Selection

```xml
<my:Control my:TypeName="UocDropDownList" 
            my:Name="TimeZone"
            my:Caption="Time Zone">
  <my:Properties>
    <!-- Load from system time zones -->
    <my:Property my:Name="ItemSource" 
                 my:Value="{Binding Source=schema, Path=TimeZone.LocalizedAllowedValues}"/>
    <my:Property my:Name="ValuePath" my:Value="Value"/>
    <my:Property my:Name="CaptionPath" my:Value="Caption"/>
    <my:Property my:Name="SortDirection" my:Value="Ascending"/>
    <my:Property my:Name="DefaultValue" my:Value="UTC"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=TimeZone}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=TimeZone}"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: Options Not Appearing

**Cause**: ItemSource binding not resolving or Options not defined.

**Solution**: Verify either Options or ItemSource is properly configured:
```xml
<!-- Static options -->
<my:Options>
  <my:Option my:Caption="Option 1" my:Value="1"/>
</my:Options>
<!-- OR Dynamic options -->
<my:Property my:Name="ItemSource" my:Value="{Binding ...}"/>
```

### Issue: Selected Value Not Saving

**Cause**: Value path doesn't match data structure.

**Solution**: Ensure ValuePath matches the attribute in ItemSource:
```xml
<my:Property my:Name="ValuePath" my:Value="ObjectID"/>
<!-- Must match structure of ItemSource objects -->
```

### Issue: Cascading Dropdown Not Updating

**Cause**: Filter expression not re-evaluating.

**Solution**: Use MUSTAPPLY for null-safe filter building:
```xml
<my:Property my:Name="Filter" 
             my:Value="%EXP_MUSTAPPLY_'/Location[Company=&quot;' + 
                      {Binding Source=object, Path=Company} + '&quot;]'_END%"/>
```

### Issue: Empty Option Not Available

**Cause**: No empty value configured.

**Solution**: Add EmptyValue property:
```xml
<my:Property my:Name="EmptyValue" my:Value=""/>
<!-- Or add empty option -->
<my:Option my:Caption="-- Select --" my:Value=""/>
```

## Performance Tips

1. **Limit Dynamic Items**: Use filters to reduce option count
2. **Cache Static Lists**: Use schema LocalizedAllowedValues when possible
3. **Avoid Complex Filters**: Simplify XPath expressions
4. **Use ValuePath**: More efficient than full object binding
5. **Consider UocRadioButtonList**: For small option sets (< 5 items)

## Accessibility

- Full keyboard navigation support
- Screen reader compatible
- ARIA labels and roles
- Keyboard shortcuts:
  - `↑/↓`: Navigate options
  - `Enter`: Select option
  - `Escape`: Close dropdown
  - `Home/End`: Jump to first/last option
  - Type to search options

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality)

## Related Controls

- [UocRadioButtonList](UocRadioButtonList) - For small option sets
- [UocMultiSelect](UocMultiSelect) - For multiple selections
- [UocIdentityPicker](UocIdentityPicker) - For resource references
- [UocCheckBox](UocCheckBox) - For boolean choices

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Advanced Patterns](Advanced-Patterns#cascading-field-dependencies) - Complex dropdown scenarios
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding data bindings