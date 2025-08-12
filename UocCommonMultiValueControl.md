# UocCommonMultiValueControl

The common multi-value control manages arrays of simple data types (strings, integers, dates) with an intuitive interface for adding, editing, and removing multiple values. It's essential for handling multi-valued attributes that aren't references.

## Overview

The UocCommonMultiValueControl offers:
- **Multiple Values**: Manage arrays of strings, integers, or dates
- **Inline Editing**: Add, edit, and remove values directly
- **Preview Mode**: Collapsed view with expandable details
- **Validation**: Per-value and collection-level validation
- **Sorting**: Automatic or manual ordering
- **Bulk Operations**: Import/export multiple values
- **Duplicate Detection**: Prevent duplicate entries

> **Note**: For multi-valued reference attributes, use [UocListView](UocListView) or [UocIdentityPicker](UocIdentityPicker) instead.

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocCommonMultiValueControl" |
| my:Name | No | String | - | Unique identifier for the control |
| my:Caption | No | String/Binding | - | Display label for the control |
| my:Description | No | String/Binding | - | Tooltip text |
| my:RightsLevel | No | Binding | - | Permission level required |
| my:Visible | No | Boolean/Expression | true | Control visibility |
| my:Enabled | No | Boolean/Expression | true | Control enabled state |
| my:ExpandArea | No | Boolean | false | Use full width display |

## Properties

### Core Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **Source** | Binding | Yes* | - | Data source for values |
| **Target** | Binding | Yes* | - | Data target for saving |
| **Text** | Binding | No** | - | Combined source/target (legacy) |
| **DataType** | String | Yes | String | Value type: "String", "Integer", or "DateTime" |
| **Required** | Boolean | No | false | At least one value required |
| **ReadOnly** | Boolean | No | false | Disables editing |

*Use either Source/Target OR Text
**Legacy property - acts as both Source and Target

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **PreviewCount** | Integer | No | 3 | Number of items shown in collapsed view |
| **ShowAddButton** | Boolean | No | true | Display add button |
| **ShowRemoveButton** | Boolean | No | true | Display remove buttons |
| **Rows** | Integer | No | 5 | Visible rows in expanded view |
| **MaxItems** | Integer | No | - | Maximum number of values |
| **MinItems** | Integer | No | - | Minimum number of values |

### Validation Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **RegularExpression** | String | No | - | Regex pattern for validation |
| **RegularExpressionErrorMessage** | String | No | - | Error message for regex failure |
| **AllowDuplicates** | Boolean | No | false | Allow duplicate values |
| **ValidationErrorMessage** | String | No | - | Custom validation message |
| **MaxLength** | Integer | No | - | Maximum length per value (strings) |

### Behavior Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **SortValues** | Boolean | No | false | Auto-sort values |
| **SortDirection** | String | No | Ascending | Sort order |
| **TrimWhitespace** | Boolean | No | true | Trim spaces from values |
| **CaseSensitive** | Boolean | No | false | Case-sensitive duplicates |

## Usage Examples

### Basic String Multi-Value

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="Keywords"
            my:Caption="{Binding Source=schema, Path=Keywords.DisplayName}"
            my:Description="{Binding Source=schema, Path=Keywords.Description}"
            my:RightsLevel="{Binding Source=rights, Path=Keywords}">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="String"/>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Keywords}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Keywords}"/>
  </my:Properties>
</my:Control>
```

### Email Addresses with Validation

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="EmailAddresses"
            my:Caption="Email Addresses"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="String"/>
    <my:Property my:Name="RegularExpression" 
                 my:Value="^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Please enter valid email addresses"/>
    <my:Property my:Name="AllowDuplicates" my:Value="false"/>
    <my:Property my:Name="MaxItems" my:Value="5"/>
    <my:Property my:Name="PreviewCount" my:Value="2"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmailAddresses}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmailAddresses}"/>
  </my:Properties>
</my:Control>
```

### Phone Numbers Collection

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="PhoneNumbers"
            my:Caption="Phone Numbers">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="String"/>
    <my:Property my:Name="RegularExpression" 
                 my:Value="^\+?[1-9]\d{1,14}$|^\(\d{3}\) \d{3}-\d{4}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Enter valid phone numbers"/>
    <my:Property my:Name="MinItems" my:Value="1"/>
    <my:Property my:Name="MaxItems" my:Value="3"/>
    <my:Property my:Name="AllowDuplicates" my:Value="false"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=PhoneNumbers}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=PhoneNumbers}"/>
  </my:Properties>
</my:Control>
```

### Integer Values with Range

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="PriorityLevels"
            my:Caption="Priority Levels">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="Integer"/>
    <my:Property my:Name="RegularExpression" my:Value="^[1-5]$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Priority must be between 1 and 5"/>
    <my:Property my:Name="SortValues" my:Value="true"/>
    <my:Property my:Name="AllowDuplicates" my:Value="false"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=PriorityLevels}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=PriorityLevels}"/>
  </my:Properties>
</my:Control>
```

### Date Collection

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="ImportantDates"
            my:Caption="Important Dates">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="DateTime"/>
    <my:Property my:Name="SortValues" my:Value="true"/>
    <my:Property my:Name="SortDirection" my:Value="Ascending"/>
    <my:Property my:Name="MaxItems" my:Value="10"/>
    <my:Property my:Name="PreviewCount" my:Value="3"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ImportantDates}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ImportantDates}"/>
  </my:Properties>
</my:Control>
```

### Skills with Minimum Requirements

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="Skills"
            my:Caption="Technical Skills"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="String"/>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="MinItems" my:Value="3"/>
    <my:Property my:Name="MaxItems" my:Value="20"/>
    <my:Property my:Name="MaxLength" my:Value="50"/>
    <my:Property my:Name="AllowDuplicates" my:Value="false"/>
    <my:Property my:Name="CaseSensitive" my:Value="false"/>
    <my:Property my:Name="SortValues" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Skills}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Skills}"/>
  </my:Properties>
</my:Control>
```

### IP Addresses with Validation

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="IPAddresses"
            my:Caption="Allowed IP Addresses">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="String"/>
    <my:Property my:Name="RegularExpression" 
                 my:Value="^(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Enter valid IPv4 addresses (e.g., 192.168.1.1)"/>
    <my:Property my:Name="AllowDuplicates" my:Value="false"/>
    <my:Property my:Name="PreviewCount" my:Value="5"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AllowedIPAddresses}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AllowedIPAddresses}"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Tags/Keywords Management

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="Tags"
            my:Caption="Tags">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="String"/>
    <my:Property my:Name="MaxLength" my:Value="30"/>
    <my:Property my:Name="MaxItems" my:Value="10"/>
    <my:Property my:Name="AllowDuplicates" my:Value="false"/>
    <my:Property my:Name="CaseSensitive" my:Value="false"/>
    <my:Property my:Name="TrimWhitespace" my:Value="true"/>
    <my:Property my:Name="SortValues" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Tags}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Tags}"/>
  </my:Properties>
</my:Control>
```

### Cost Center Codes

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="CostCenters"
            my:Caption="Cost Centers">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="String"/>
    <my:Property my:Name="RegularExpression" my:Value="^CC-\d{6}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Format: CC-123456"/>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="MinItems" my:Value="1"/>
    <my:Property my:Name="AllowDuplicates" my:Value="false"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=CostCenters}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=CostCenters}"/>
  </my:Properties>
</my:Control>
```

### Language Proficiencies

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="Languages"
            my:Caption="Languages Spoken">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="String"/>
    <my:Property my:Name="MaxItems" my:Value="10"/>
    <my:Property my:Name="AllowDuplicates" my:Value="false"/>
    <my:Property my:Name="CaseSensitive" my:Value="false"/>
    <my:Property my:Name="SortValues" my:Value="true"/>
    <my:Property my:Name="PreviewCount" my:Value="3"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Languages}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Languages}"/>
  </my:Properties>
</my:Control>
```

### Certificate Expiry Dates

```xml
<my:Control my:TypeName="UocCommonMultiValueControl" 
            my:Name="CertificateExpiries"
            my:Caption="Certificate Expiry Dates">
  <my:Properties>
    <my:Property my:Name="DataType" my:Value="DateTime"/>
    <my:Property my:Name="SortValues" my:Value="true"/>
    <my:Property my:Name="SortDirection" my:Value="Ascending"/>
    <my:Property my:Name="PreviewCount" my:Value="2"/>
    <my:Property my:Name="Rows" my:Value="10"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=CertificateExpiries}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=CertificateExpiries}"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: Values Not Saving

**Cause**: DataType mismatch with attribute type.

**Solution**: Ensure DataType matches attribute:
```xml
<!-- For string array attributes -->
<my:Property my:Name="DataType" my:Value="String"/>
<!-- For integer array attributes -->
<my:Property my:Name="DataType" my:Value="Integer"/>
<!-- For datetime array attributes -->
<my:Property my:Name="DataType" my:Value="DateTime"/>
```

### Issue: Cannot Add More Values

**Cause**: MaxItems limit reached.

**Solution**: Check MaxItems property:
```xml
<my:Property my:Name="MaxItems" my:Value="10"/>
```

### Issue: Duplicate Values Appearing

**Cause**: AllowDuplicates set to true or case sensitivity issue.

**Solution**: Configure duplicate prevention:
```xml
<my:Property my:Name="AllowDuplicates" my:Value="false"/>
<my:Property my:Name="CaseSensitive" my:Value="false"/>
```

### Issue: Preview Shows Wrong Count

**Cause**: PreviewCount not configured.

**Solution**: Set appropriate preview count:
```xml
<my:Property my:Name="PreviewCount" my:Value="3"/>
```

### Issue: Validation Not Working

**Cause**: Regular expression syntax error.

**Solution**: Test and correct regex pattern:
```xml
<my:Property my:Name="RegularExpression" my:Value="^[A-Z0-9]+$"/>
<my:Property my:Name="RegularExpressionErrorMessage" my:Value="Only uppercase letters and numbers"/>
```

## Performance Tips

1. **Limit MaxItems** to reasonable numbers (< 100)
2. **Use PreviewCount** to reduce initial rendering
3. **Enable Sorting** only when necessary
4. **Avoid Complex Regex** for large collections
5. **Use Pagination** for very large lists (consider UocListView instead)
6. **Batch Validation** for bulk imports

## Accessibility

- Full keyboard support for all operations
- Screen reader compatible
- Keyboard shortcuts:
  - `Tab`: Navigate between values
  - `Enter`: Add new value
  - `Delete`: Remove selected value
  - `Ctrl+A`: Select all text in field
  - `Escape`: Cancel current edit
- ARIA labels for all interactive elements
- Focus management during add/remove

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality)

## Limitations

- **Not for References**: Cannot handle reference attributes (use UocListView/UocIdentityPicker)
- **Not for Booleans**: Multi-valued Boolean not supported
- **Performance**: Large collections (>100 items) may impact performance
- **Complex Objects**: Only simple data types supported

## Related Controls

- [UocListView](UocListView) - For multi-valued reference attributes
- [UocIdentityPicker](UocIdentityPicker) - For selecting multiple resources
- [UocTextBox](UocTextBox) - For single string values
- [UocNumericBox](UocNumericBox) - For single numeric values

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding data bindings
- [Advanced Patterns](Advanced-Patterns) - Complex multi-value scenarios
- [Migration Guide](Migration-From-MIM-Portal) - Migrating from MIM Portal