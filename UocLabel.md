# UocLabel

The label control displays read-only text or bound data values with optional formatting. It's commonly used for displaying static information, calculated values, or field values that users cannot edit.

## Overview

The UocLabel offers:
- **Read-Only Display**: Present non-editable information
- **Data Binding**: Display values from any data source
- **Text Formatting**: Bold and italic styling options
- **Expression Support**: Display calculated or concatenated values
- **Localization**: Support for localized text
- **Dynamic Content**: Update based on other field changes
- **HTML Support**: Basic HTML rendering capabilities

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocLabel" |
| my:Name | No | String | - | Unique identifier for the control |
| my:Caption | No | String/Binding | - | Label prefix text |
| my:Description | No | String/Binding | - | Tooltip text |
| my:Visible | No | Boolean/Expression | true | Control visibility |
| my:ExpandArea | No | Boolean | false | Use full width display |

## Properties

### Core Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **Text** | String/Binding/Expression | No* | - | Static text or expression to display |
| **Source** | Binding | No* | - | Data source for the display value |
| **Value** | Binding | No* | - | Alternative to Source (legacy) |
| **DefaultValue** | String | No | - | Default text when no value |

*Use either Text OR Source/Value

### Formatting Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **TextStyleBold** | Boolean | No | false | Display text in bold |
| **TextStyleItalic** | Boolean | No | false | Display text in italic |
| **TextStyleUnderline** | Boolean | No | false | Underline the text |
| **TextColor** | String | No | - | Text color (CSS color value) |
| **FontSize** | String | No | - | Font size (CSS size value) |
| **TextAlign** | String | No | left | Text alignment (left, center, right) |

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **Format** | String | No | - | Display format string |
| **DateFormat** | String | No | - | Date formatting for DateTime values |
| **NullValueText** | String | No | - | Text shown when value is null/empty |
| **TruncateLength** | Integer | No | - | Maximum characters to display |
| **ShowTooltip** | Boolean | No | false | Show full value in tooltip if truncated |

## Usage Examples

### Basic Static Label

```xml
<my:Control my:TypeName="UocLabel" 
            my:Name="InstructionLabel">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="Please fill out all required fields before submitting."/>
    <my:Property my:Name="TextStyleBold" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Display Bound Value

```xml
<my:Control my:TypeName="UocLabel" 
            my:Name="DisplayName"
            my:Caption="Full Name:">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DisplayName}"/>
    <my:Property my:Name="NullValueText" my:Value="(not specified)"/>
  </my:Properties>
</my:Control>
```

### Calculated Display with Expression

```xml
<my:Control my:TypeName="UocLabel" 
            my:Name="AccountStatus"
            my:Caption="Account Status:">
  <my:Properties>
    <my:Property my:Name="Text" 
                 my:Value="%EXP_{Binding Source=object, Path=AccountDisabled} == true ? 
                          'Disabled' : 'Active'_END%"/>
    <my:Property my:Name="TextColor" 
                 my:Value="%EXP_{Binding Source=object, Path=AccountDisabled} == true ? 
                          'red' : 'green'_END%"/>
    <my:Property my:Name="TextStyleBold" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Formatted Date Display

```xml
<my:Control my:TypeName="UocLabel" 
            my:Name="CreatedDate"
            my:Caption="Created:">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=CreatedTime}"/>
    <my:Property my:Name="DateFormat" my:Value="MMMM dd, yyyy 'at' h:mm tt"/>
    <my:Property my:Name="NullValueText" my:Value="Unknown"/>
  </my:Properties>
</my:Control>
```

### Concatenated Values

```xml
<my:Control my:TypeName="UocLabel" 
            my:Name="FullAddress"
            my:Caption="Office Location:">
  <my:Properties>
    <my:Property my:Name="Text" 
                 my:Value="%EXP_{Binding Source=object, Path=City} + ', ' + 
                          {Binding Source=object, Path=State} + ' ' + 
                          {Binding Source=object, Path=PostalCode}_END%"/>
  </my:Properties>
</my:Control>
```

### Status Indicator with Styling

```xml
<my:Control my:TypeName="UocLabel" 
            my:Name="ApprovalStatus"
            my:Caption="Approval:">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ApprovalStatus}"/>
    <my:Property my:Name="TextStyleBold" my:Value="true"/>
    <my:Property my:Name="TextColor" 
                 my:Value="%EXP_{Binding Source=object, Path=ApprovalStatus} == 'Approved' ? 'green' : 
                          {Binding Source=object, Path=ApprovalStatus} == 'Rejected' ? 'red' : 
                          'orange'_END%"/>
  </my:Properties>
</my:Control>
```

### Truncated Description

```xml
<my:Control my:TypeName="UocLabel" 
            my:Name="DescriptionPreview"
            my:Caption="Description:">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Description}"/>
    <my:Property my:Name="TruncateLength" my:Value="100"/>
    <my:Property my:Name="ShowTooltip" my:Value="true"/>
    <my:Property my:Name="NullValueText" my:Value="No description available"/>
  </my:Properties>
</my:Control>
```

### Localized Label

```xml
<my:Control my:TypeName="UocLabel" 
            my:Name="WelcomeMessage">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="{Binding Source=localization, Path=WelcomeMessage}"/>
    <my:Property my:Name="TextStyleBold" my:Value="true"/>
    <my:Property my:Name="FontSize" my:Value="16px"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Field Value Display

```xml
<!-- Read-only field display -->
<my:Control my:TypeName="UocLabel" 
            my:Name="EmployeeID"
            my:Caption="Employee ID:">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeID}"/>
    <my:Property my:Name="NullValueText" my:Value="Not assigned"/>
  </my:Properties>
</my:Control>
```

### Status Messages

```xml
<!-- Dynamic status message -->
<my:Control my:TypeName="UocLabel" 
            my:Name="ValidationMessage">
  <my:Properties>
    <my:Property my:Name="Text" 
                 my:Value="%EXP_{Binding Source=object, Path=IsValid} == false ? 
                          'Please correct the errors before submitting.' : 
                          'All fields are valid.'_END%"/>
    <my:Property my:Name="TextColor" 
                 my:Value="%EXP_{Binding Source=object, Path=IsValid} == false ? 
                          '#CC0000' : '#00AA00'_END%"/>
    <my:Property my:Name="TextStyleItalic" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Information Banner

```xml
<!-- Information or warning banner -->
<my:Control my:TypeName="UocLabel" 
            my:Name="InfoBanner"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="Text" 
                 my:Value="⚠️ This account will expire in {Binding Source=object, Path=DaysUntilExpiry} days."/>
    <my:Property my:Name="Visible" 
                 my:Value="%EXP_{Binding Source=object, Path=DaysUntilExpiry} < 30_END%"/>
    <my:Property my:Name="TextStyleBold" my:Value="true"/>
    <my:Property my:Name="TextColor" my:Value="#FF6600"/>
  </my:Properties>
</my:Control>
```

### Calculated Fields

```xml
<!-- Display calculated age -->
<my:Control my:TypeName="UocLabel" 
            my:Name="Age"
            my:Caption="Age:">
  <my:Properties>
    <my:Property my:Name="Text" 
                 my:Value="%EXP_DateDiff('year', {Binding Source=object, Path=BirthDate}, Today()) + ' years'_END%"/>
  </my:Properties>
</my:Control>
```

### Multi-Value Display

```xml
<!-- Display multiple values as comma-separated -->
<my:Control my:TypeName="UocLabel" 
            my:Name="GroupMemberships"
            my:Caption="Groups:">
  <my:Properties>
    <my:Property my:Name="Text" 
                 my:Value="%EXP_Join({Binding Source=object, Path=MemberOf}, ', ')_END%"/>
    <my:Property my:Name="TruncateLength" my:Value="200"/>
    <my:Property my:Name="ShowTooltip" my:Value="true"/>
    <my:Property my:Name="NullValueText" my:Value="No group memberships"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: Text Not Displaying

**Cause**: Neither Text nor Source property is set.

**Solution**: Set either Text or Source:
```xml
<my:Property my:Name="Text" my:Value="Static text"/>
<!-- OR -->
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=FieldName}"/>
```

### Issue: Expression Not Evaluating

**Cause**: Incorrect expression syntax.

**Solution**: Use proper expression wrapper:
```xml
<my:Property my:Name="Text" my:Value="%EXP_expression_here_END%"/>
```

### Issue: Date Not Formatting

**Cause**: DateFormat only works with DateTime values.

**Solution**: Ensure source is DateTime type:
```xml
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DateField}"/>
<my:Property my:Name="DateFormat" my:Value="MM/dd/yyyy"/>
```

### Issue: Styles Not Applying

**Cause**: Boolean values as strings.

**Solution**: Use proper boolean values:
```xml
<my:Property my:Name="TextStyleBold" my:Value="true"/>
<!-- Not "true" as string -->
```

## Performance Tips

1. **Avoid Complex Expressions** in frequently updated labels
2. **Use TruncateLength** for long text values
3. **Cache Calculated Values** when possible
4. **Minimize Bindings** in static labels
5. **Use DefaultValue** for better initial rendering

## Accessibility

- Screen reader compatible
- ARIA labels automatically generated
- Tooltips provide additional context
- High contrast mode support
- Semantic HTML output

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ✅ Full support

## Date Format Patterns

Common DateFormat patterns:
- `MM/dd/yyyy` - 12/31/2023
- `yyyy-MM-dd` - 2023-12-31
- `MMMM d, yyyy` - December 31, 2023
- `MMM dd, yyyy h:mm tt` - Dec 31, 2023 3:30 PM
- `dddd, MMMM d` - Sunday, December 31

## Related Controls

- [UocTextBox](UocTextBox) - For editable text
- [UocHyperLink](UocHyperLink) - For clickable links
- [UocCaptionControl](UocCaptionControl) - For section headers
- [UocHtmlSummary](UocHtmlSummary) - For rich HTML content

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding data bindings
- [Expressions](Expressions) - Using expressions for dynamic content
- [Localization Guide](Localization-Guide) - Implementing localized labels