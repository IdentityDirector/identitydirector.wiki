# UocNumericBox

The numeric box control provides specialized input for integer and decimal values with built-in validation, formatting, and range constraints. It ensures data integrity for numeric attributes while offering a user-friendly input experience.

## Overview

The UocNumericBox offers:
- **Type Safety**: Enforces numeric-only input
- **Range Validation**: Min/max value constraints
- **Format Support**: Integer, decimal, percentage, currency
- **Increment Controls**: Spinner buttons for value adjustment
- **Keyboard Support**: Arrow keys for increment/decrement
- **Localization**: Number format based on user locale
- **Calculation Support**: Basic arithmetic expressions

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocNumericBox" |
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
| **Source** | Binding | Yes* | - | Data source for the numeric value |
| **Target** | Binding | Yes* | - | Data target for saving the value |
| **Value** | Binding | No** | - | Combined source/target (legacy) |
| **Required** | Boolean | No | false | Makes input mandatory |
| **ReadOnly** | Boolean | No | false | Disables editing |
| **DefaultValue** | Number | No | - | Initial value |

*Use either Source/Target OR Value
**Deprecated - use Source/Target instead

### Validation Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **MinValue** | Number | No | - | Minimum allowed value |
| **MaxValue** | Number | No | - | Maximum allowed value |
| **Step** | Number | No | 1 | Increment/decrement step size |
| **DecimalPlaces** | Integer | No | 0 | Number of decimal places |
| **AllowNegative** | Boolean | No | true | Allow negative numbers |
| **AllowZero** | Boolean | No | true | Allow zero value |
| **ValidationErrorMessage** | String | No | - | Custom validation message |

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **NumberFormat** | String | No | Number | Format type: "Number", "Decimal", "Percentage", "Currency" |
| **ThousandsSeparator** | Boolean | No | true | Show thousands separator |
| **ShowSpinners** | Boolean | No | true | Display increment/decrement buttons |
| **Prefix** | String | No | - | Text before the number |
| **Suffix** | String | No | - | Text after the number |
| **Width** | String | No | Auto | Control width (e.g., "100px", "50%") |

## Usage Examples

### Basic Integer Input

```xml
<my:Control my:TypeName="UocNumericBox" 
            my:Name="EmployeeID"
            my:Caption="{Binding Source=schema, Path=EmployeeID.DisplayName}"
            my:Description="{Binding Source=schema, Path=EmployeeID.Description}"
            my:RightsLevel="{Binding Source=rights, Path=EmployeeID}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="MinValue" my:Value="1000"/>
    <my:Property my:Name="MaxValue" my:Value="999999"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeID}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeID}"/>
  </my:Properties>
</my:Control>
```

### Percentage Input

```xml
<my:Control my:TypeName="UocNumericBox" 
            my:Name="Utilization"
            my:Caption="Resource Utilization">
  <my:Properties>
    <my:Property my:Name="NumberFormat" my:Value="Percentage"/>
    <my:Property my:Name="MinValue" my:Value="0"/>
    <my:Property my:Name="MaxValue" my:Value="100"/>
    <my:Property my:Name="DecimalPlaces" my:Value="2"/>
    <my:Property my:Name="Step" my:Value="0.5"/>
    <my:Property my:Name="Suffix" my:Value="%"/>
    <my:Property my:Name="DefaultValue" my:Value="0"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=UtilizationPercentage}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=UtilizationPercentage}"/>
  </my:Properties>
</my:Control>
```

### Currency Input

```xml
<my:Control my:TypeName="UocNumericBox" 
            my:Name="Salary"
            my:Caption="Annual Salary"
            my:Visible="%EXP_{Binding Source=user, Path=Department} == 'HR'_END%">
  <my:Properties>
    <my:Property my:Name="NumberFormat" my:Value="Currency"/>
    <my:Property my:Name="MinValue" my:Value="0"/>
    <my:Property my:Name="MaxValue" my:Value="999999"/>
    <my:Property my:Name="DecimalPlaces" my:Value="2"/>
    <my:Property my:Name="ThousandsSeparator" my:Value="true"/>
    <my:Property my:Name="Prefix" my:Value="$"/>
    <my:Property my:Name="AllowNegative" my:Value="false"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AnnualSalary}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AnnualSalary}"/>
  </my:Properties>
</my:Control>
```

### Mailbox Quota Configuration

```xml
<my:Control my:TypeName="UocNumericBox" 
            my:Name="MailboxQuota"
            my:Caption="Mailbox Quota (GB)">
  <my:Properties>
    <my:Property my:Name="MinValue" my:Value="1"/>
    <my:Property my:Name="MaxValue" my:Value="100"/>
    <my:Property my:Name="DefaultValue" my:Value="5"/>
    <my:Property my:Name="Step" my:Value="1"/>
    <my:Property my:Name="Suffix" my:Value="GB"/>
    <my:Property my:Name="ShowSpinners" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=MailboxQuota}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=MailboxQuota}"/>
  </my:Properties>
</my:Control>
```

### Age Calculation with Validation

```xml
<my:Control my:TypeName="UocNumericBox" 
            my:Name="Age"
            my:Caption="Age">
  <my:Properties>
    <my:Property my:Name="MinValue" my:Value="16"/>
    <my:Property my:Name="MaxValue" my:Value="100"/>
    <my:Property my:Name="AllowNegative" my:Value="false"/>
    <my:Property my:Name="ValidationErrorMessage" 
                 my:Value="Age must be between 16 and 100"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Age}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Age}"/>
  </my:Properties>
</my:Control>
```

### Priority Level with Limited Range

```xml
<my:Control my:TypeName="UocNumericBox" 
            my:Name="Priority"
            my:Caption="Priority Level">
  <my:Properties>
    <my:Property my:Name="MinValue" my:Value="1"/>
    <my:Property my:Name="MaxValue" my:Value="5"/>
    <my:Property my:Name="DefaultValue" my:Value="3"/>
    <my:Property my:Name="ShowSpinners" my:Value="true"/>
    <my:Property my:Name="Width" my:Value="80px"/>
    <my:Property my:Name="ValidationErrorMessage" 
                 my:Value="Priority must be between 1 (lowest) and 5 (highest)"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Priority}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Priority}"/>
  </my:Properties>
</my:Control>
```

### Dynamic Range Based on Other Fields

```xml
<my:Control my:TypeName="UocNumericBox" 
            my:Name="DirectReports"
            my:Caption="Number of Direct Reports"
            my:Enabled="%EXP_{Binding Source=object, Path=IsManager} == true_END%">
  <my:Properties>
    <my:Property my:Name="MinValue" my:Value="0"/>
    <my:Property my:Name="MaxValue" 
                 my:Value="%EXP_{Binding Source=object, Path=JobLevel} == 'Executive' ? 
                          '50' : '20'_END%"/>
    <my:Property my:Name="AllowNegative" my:Value="false"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DirectReportCount}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=DirectReportCount}"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Resource Allocation

```xml
<!-- CPU allocation -->
<my:Control my:TypeName="UocNumericBox" 
            my:Name="CPUCores"
            my:Caption="CPU Cores">
  <my:Properties>
    <my:Property my:Name="MinValue" my:Value="1"/>
    <my:Property my:Name="MaxValue" my:Value="32"/>
    <my:Property my:Name="Step" my:Value="1"/>
    <my:Property my:Name="DefaultValue" my:Value="2"/>
    <my:Property my:Name="ShowSpinners" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AllocatedCPUCores}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AllocatedCPUCores}"/>
  </my:Properties>
</my:Control>

<!-- Memory allocation -->
<my:Control my:TypeName="UocNumericBox" 
            my:Name="Memory"
            my:Caption="Memory (GB)">
  <my:Properties>
    <my:Property my:Name="MinValue" my:Value="1"/>
    <my:Property my:Name="MaxValue" my:Value="256"/>
    <my:Property my:Name="Step" my:Value="1"/>
    <my:Property my:Name="DefaultValue" my:Value="4"/>
    <my:Property my:Name="Suffix" my:Value="GB"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AllocatedMemoryGB}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AllocatedMemoryGB}"/>
  </my:Properties>
</my:Control>
```

### Budget Management

```xml
<!-- Department budget -->
<my:Control my:TypeName="UocNumericBox" 
            my:Name="Budget"
            my:Caption="Annual Budget">
  <my:Properties>
    <my:Property my:Name="NumberFormat" my:Value="Currency"/>
    <my:Property my:Name="MinValue" my:Value="0"/>
    <my:Property my:Name="MaxValue" my:Value="10000000"/>
    <my:Property my:Name="DecimalPlaces" my:Value="2"/>
    <my:Property my:Name="ThousandsSeparator" my:Value="true"/>
    <my:Property my:Name="Prefix" my:Value="$"/>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DepartmentBudget}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=DepartmentBudget}"/>
  </my:Properties>
</my:Control>
```

### Scoring System

```xml
<!-- Performance score -->
<my:Control my:TypeName="UocNumericBox" 
            my:Name="PerformanceScore"
            my:Caption="Performance Rating">
  <my:Properties>
    <my:Property my:Name="MinValue" my:Value="0"/>
    <my:Property my:Name="MaxValue" my:Value="10"/>
    <my:Property my:Name="DecimalPlaces" my:Value="1"/>
    <my:Property my:Name="Step" my:Value="0.5"/>
    <my:Property my:Name="DefaultValue" my:Value="5"/>
    <my:Property my:Name="Width" my:Value="100px"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=PerformanceScore}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=PerformanceScore}"/>
  </my:Properties>
</my:Control>
```

### Time Duration

```xml
<!-- Contract duration in months -->
<my:Control my:TypeName="UocNumericBox" 
            my:Name="ContractDuration"
            my:Caption="Contract Duration"
            my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor'_END%">
  <my:Properties>
    <my:Property my:Name="MinValue" my:Value="1"/>
    <my:Property my:Name="MaxValue" my:Value="24"/>
    <my:Property my:Name="DefaultValue" my:Value="6"/>
    <my:Property my:Name="Suffix" my:Value="months"/>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ContractDurationMonths}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ContractDurationMonths}"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: Non-Numeric Characters Accepted

**Cause**: Attribute type mismatch or validation not configured.

**Solution**: Ensure proper integer/number attribute type:
```xml
<my:Property my:Name="MinValue" my:Value="0"/>
<my:Property my:Name="MaxValue" my:Value="999"/>
<!-- Attribute must be Integer or Number type in schema -->
```

### Issue: Value Not Saving

**Cause**: Value outside allowed range or type mismatch.

**Solution**: Check min/max constraints:
```xml
<my:Property my:Name="MinValue" my:Value="1"/>
<my:Property my:Name="MaxValue" my:Value="100"/>
<my:Property my:Name="ValidationErrorMessage" 
             my:Value="Value must be between 1 and 100"/>
```

### Issue: Decimal Values Not Working

**Cause**: DecimalPlaces not configured or attribute is integer type.

**Solution**: Configure for decimal support:
```xml
<my:Property my:Name="DecimalPlaces" my:Value="2"/>
<!-- Ensure attribute supports decimal values -->
```

### Issue: Spinner Buttons Not Appearing

**Cause**: ShowSpinners disabled or read-only mode.

**Solution**: Enable spinners explicitly:
```xml
<my:Property my:Name="ShowSpinners" my:Value="true"/>
<my:Property my:Name="ReadOnly" my:Value="false"/>
```

## Performance Tips

1. **Use Integer Type** when decimals aren't needed
2. **Set Reasonable Ranges** to prevent invalid input
3. **Disable Spinners** for large ranges (use keyboard input)
4. **Cache Calculations** in hidden fields
5. **Use Step Property** for logical increments
6. **Minimize Validation Messages** length

## Accessibility

- Full keyboard support
- Screen reader compatible
- Keyboard shortcuts:
  - `↑`: Increment value by step
  - `↓`: Decrement value by step
  - `Page Up`: Increment by 10 × step
  - `Page Down`: Decrement by 10 × step
  - `Home`: Set to minimum value
  - `End`: Set to maximum value
  - `Tab`: Navigate to next field

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality, no spinners)

## Related Controls

- [UocTextBox](UocTextBox) - For free-form numeric input
- [UocSlider](UocSlider) - For visual range selection
- [UocDropDownList](UocDropDownList) - For predefined numeric values
- [UocDateTimeControl](UocDateTimeControl) - For date/time values

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding data bindings
- [Expressions](Expressions) - Using calculations in expressions
- [Advanced Patterns](Advanced-Patterns) - Complex numeric scenarios