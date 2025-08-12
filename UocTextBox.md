# UocTextBox

The text box control provides versatile string input with support for single-line text, multi-line text areas, validation patterns, and uniqueness checking. It's the most commonly used control for text data entry.

## Overview

The UocTextBox offers:
- **Flexible Input**: Single-line or multi-line text entry
- **Validation**: Regular expressions and uniqueness checking
- **Length Control**: Maximum character limits
- **Format Support**: Email, URL, phone number patterns
- **Password Input**: Secure text entry option
- **Auto-Complete**: Suggestions from previous entries
- **Rich Text**: Optional formatting capabilities

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocTextBox" |
| my:Name | No | String | - | Unique identifier for the control |
| my:Caption | No | String/Binding | - | Display label for the control |
| my:Description | No | String/Binding | - | Tooltip text |
| my:RightsLevel | No | Binding | - | Permission level required |
| my:Visible | No | Boolean/Expression | true | Control visibility |
| my:Enabled | No | Boolean/Expression | true | Control enabled state |
| my:ExpandArea | No | Boolean | false | Use full width for multi-line |

## Properties

### Core Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **Source** | Binding | Yes* | - | Data source for the text value |
| **Target** | Binding | Yes* | - | Data target for saving the value |
| **Text** | Binding | No** | - | Combined source/target (legacy) |
| **Required** | Boolean | No | false | Makes input mandatory |
| **ReadOnly** | Boolean | No | false | Disables editing |
| **DefaultValue** | String | No | - | Initial text value |

*Use either Source/Target OR Text
**Legacy property - acts as both Source and Target

### Validation Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **RegularExpression** | String | No | - | Regex pattern for validation |
| **RegularExpressionErrorMessage** | String | No | - | Error message for regex validation |
| **UniquenessValidationXPath** | String | No | - | XPath to check uniqueness (%VALUE% placeholder) |
| **UniquenessErrorMessage** | String | No | - | Error message for uniqueness violation |
| **MaxLength** | Integer | No | - | Maximum character count |
| **MinLength** | Integer | No | - | Minimum character count |
| **ValidationErrorMessage** | String | No | - | Generic validation message |

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **Rows** | Integer | No | 1 | Number of visible text rows (>1 creates textarea) |
| **Columns** | Integer | No | 20 | Width in characters (deprecated) |
| **Wrap** | Boolean | No | true | Enable word wrap (deprecated) |
| **Placeholder** | String | No | - | Placeholder text when empty |
| **InputType** | String | No | text | HTML input type (text, email, url, tel, password) |
| **AutoComplete** | String | No | on | Browser autocomplete (on, off, name, email, etc.) |
| **SpellCheck** | Boolean | No | true | Enable spell checking |

## Usage Examples

### Basic Text Input

```xml
<my:Control my:TypeName="UocTextBox" 
            my:Name="FirstName"
            my:Caption="{Binding Source=schema, Path=FirstName.DisplayName}"
            my:Description="{Binding Source=schema, Path=FirstName.Description}"
            my:RightsLevel="{Binding Source=rights, Path=FirstName}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="MaxLength" my:Value="50"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=FirstName}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=FirstName}"/>
  </my:Properties>
</my:Control>
```

### Email Validation

```xml
<my:Control my:TypeName="UocTextBox" 
            my:Name="Email"
            my:Caption="Email Address">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="InputType" my:Value="email"/>
    <my:Property my:Name="RegularExpression" 
                 my:Value="^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Please enter a valid email address"/>
    <my:Property my:Name="MaxLength" my:Value="100"/>
    <my:Property my:Name="AutoComplete" my:Value="email"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Email}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Email}"/>
  </my:Properties>
</my:Control>
```

### Username with Uniqueness Check

```xml
<my:Control my:TypeName="UocTextBox" 
            my:Name="AccountName"
            my:Caption="Username">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="RegularExpression" my:Value="^[a-z][a-z0-9._-]{2,19}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Username must start with a letter, 3-20 characters, lowercase only"/>
    <my:Property my:Name="UniquenessValidationXPath" 
                 my:Value="/Person[AccountName='%VALUE%' and ObjectID!='%ObjectID%']"/>
    <my:Property my:Name="UniquenessErrorMessage" 
                 my:Value="This username is already taken"/>
    <my:Property my:Name="MaxLength" my:Value="20"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AccountName}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AccountName}"/>
  </my:Properties>
</my:Control>
```

### Multi-Line Description

```xml
<my:Control my:TypeName="UocTextBox" 
            my:Name="Description"
            my:Caption="Description"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="Rows" my:Value="5"/>
    <my:Property my:Name="MaxLength" my:Value="500"/>
    <my:Property my:Name="Placeholder" my:Value="Enter a detailed description..."/>
    <my:Property my:Name="SpellCheck" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Description}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Description}"/>
  </my:Properties>
</my:Control>
```

### Phone Number with Format Validation

```xml
<my:Control my:TypeName="UocTextBox" 
            my:Name="PhoneNumber"
            my:Caption="Phone Number">
  <my:Properties>
    <my:Property my:Name="InputType" my:Value="tel"/>
    <my:Property my:Name="RegularExpression" 
                 my:Value="^\+?[1-9]\d{1,14}$|^\(\d{3}\) \d{3}-\d{4}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Enter phone as (123) 456-7890 or +1234567890"/>
    <my:Property my:Name="Placeholder" my:Value="(123) 456-7890"/>
    <my:Property my:Name="AutoComplete" my:Value="tel"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=PhoneNumber}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=PhoneNumber}"/>
  </my:Properties>
</my:Control>
```

### URL Input with Validation

```xml
<my:Control my:TypeName="UocTextBox" 
            my:Name="Website"
            my:Caption="Website URL">
  <my:Properties>
    <my:Property my:Name="InputType" my:Value="url"/>
    <my:Property my:Name="RegularExpression" 
                 my:Value="^https?://[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}(/.*)?$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Please enter a valid URL starting with http:// or https://"/>
    <my:Property my:Name="Placeholder" my:Value="https://example.com"/>
    <my:Property my:Name="MaxLength" my:Value="255"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Website}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Website}"/>
  </my:Properties>
</my:Control>
```

### Password Input

```xml
<my:Control my:TypeName="UocTextBox" 
            my:Name="Password"
            my:Caption="Password">
  <my:Properties>
    <my:Property my:Name="InputType" my:Value="password"/>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="MinLength" my:Value="8"/>
    <my:Property my:Name="MaxLength" my:Value="128"/>
    <my:Property my:Name="RegularExpression" 
                 my:Value="^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Password must contain uppercase, lowercase, number, and special character"/>
    <my:Property my:Name="AutoComplete" my:Value="new-password"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Password}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Password}"/>
  </my:Properties>
</my:Control>
```

### Read-Only Display

```xml
<my:Control my:TypeName="UocTextBox" 
            my:Name="ObjectID"
            my:Caption="Object ID">
  <my:Properties>
    <my:Property my:Name="ReadOnly" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ObjectID}"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Name Fields with Validation

```xml
<!-- First Name -->
<my:Control my:TypeName="UocTextBox" my:Name="FirstName" my:Caption="First Name">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="MaxLength" my:Value="50"/>
    <my:Property my:Name="RegularExpression" my:Value="^[a-zA-Z\s'-]+$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Names can only contain letters, spaces, hyphens, and apostrophes"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=FirstName}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=FirstName}"/>
  </my:Properties>
</my:Control>

<!-- Last Name -->
<my:Control my:TypeName="UocTextBox" my:Name="LastName" my:Caption="Last Name">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="MaxLength" my:Value="50"/>
    <my:Property my:Name="RegularExpression" my:Value="^[a-zA-Z\s'-]+$"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=LastName}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=LastName}"/>
  </my:Properties>
</my:Control>
```

### Address Components

```xml
<!-- Street Address -->
<my:Control my:TypeName="UocTextBox" my:Name="StreetAddress" my:Caption="Street Address">
  <my:Properties>
    <my:Property my:Name="MaxLength" my:Value="100"/>
    <my:Property my:Name="Placeholder" my:Value="123 Main St"/>
    <my:Property my:Name="AutoComplete" my:Value="street-address"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=StreetAddress}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=StreetAddress}"/>
  </my:Properties>
</my:Control>

<!-- Postal Code -->
<my:Control my:TypeName="UocTextBox" my:Name="PostalCode" my:Caption="ZIP/Postal Code">
  <my:Properties>
    <my:Property my:Name="RegularExpression" my:Value="^\d{5}(-\d{4})?$|^[A-Z]\d[A-Z] \d[A-Z]\d$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Enter valid US ZIP (12345) or Canadian postal code (A1B 2C3)"/>
    <my:Property my:Name="AutoComplete" my:Value="postal-code"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=PostalCode}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=PostalCode}"/>
  </my:Properties>
</my:Control>
```

### Comments and Notes

```xml
<!-- Comments field with character counter -->
<my:Control my:TypeName="UocTextBox" 
            my:Name="Comments"
            my:Caption="Comments"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="Rows" my:Value="4"/>
    <my:Property my:Name="MaxLength" my:Value="1000"/>
    <my:Property my:Name="Placeholder" 
                 my:Value="Enter any additional comments (max 1000 characters)"/>
    <my:Property my:Name="SpellCheck" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Comments}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Comments}"/>
  </my:Properties>
</my:Control>
```

## Visual Examples

### Standard TextBox
![Standard TextBox](https://github.com/manuelkirsch/identitydirector/assets/14841731/21c3aba3-9b08-40f1-879d-091267f36102)

### Read-Only TextBox
![Read-Only TextBox](https://github.com/manuelkirsch/identitydirector/assets/14841731/58dd85f6-912a-4f9e-94ae-75e9d6d7871a)

### Required Field with Validation Error
![Required with Validation](https://github.com/manuelkirsch/identitydirector/assets/14841731/3e51dd50-5b14-425d-8f72-f2e996904678)

### Regular Expression Validation Error
![Regex Validation](https://github.com/manuelkirsch/identitydirector/assets/14841731/db7403d3-1e95-4e12-9ddc-3360427fd4db)

### MaxLength Indicator
![MaxLength Display](https://github.com/manuelkirsch/identitydirector/assets/14841731/47bf4bda-fbde-4107-ada1-591613eaba8a)
![MaxLength Warning](https://github.com/manuelkirsch/identitydirector/assets/14841731/d30d1a53-172f-4c69-a584-5285cdc2c8aa)

### Multi-Line TextArea
![TextArea with 3 Rows](https://github.com/manuelkirsch/identitydirector/assets/14841731/5acbcdf2-03b8-49c4-b090-6f320e61a8d3)

## Troubleshooting

### Issue: Validation Not Triggering

**Cause**: Regular expression syntax error or incorrect escaping.

**Solution**: Test regex and escape special characters:
```xml
<!-- Escape quotes and special characters -->
<my:Property my:Name="RegularExpression" my:Value="^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"/>
```

### Issue: Uniqueness Check Always Fails

**Cause**: XPath doesn't exclude current object.

**Solution**: Add ObjectID exclusion:
```xml
<my:Property my:Name="UniquenessValidationXPath" 
             my:Value="/Person[Email='%VALUE%' and ObjectID!='%ObjectID%']"/>
```

### Issue: Multi-Line Text Not Working

**Cause**: Rows property not set or set to 1.

**Solution**: Set Rows > 1:
```xml
<my:Property my:Name="Rows" my:Value="5"/>
<my:Property my:Name="ExpandArea" my:Value="true"/>
```

### Issue: Character Limit Not Enforced

**Cause**: MaxLength not properly configured.

**Solution**: Set explicit MaxLength:
```xml
<my:Property my:Name="MaxLength" my:Value="255"/>
```

## Performance Tips

1. **Use MaxLength** to prevent excessive data entry
2. **Optimize Regex Patterns** - avoid complex lookaheads
3. **Cache Uniqueness Checks** for frequently validated fields
4. **Limit Rows** for multi-line fields (5-10 max)
5. **Use Placeholder** instead of default values for hints
6. **Defer Validation** on keystroke for complex patterns

## Accessibility

- Full keyboard support
- Screen reader compatible with ARIA labels
- Keyboard shortcuts:
  - `Tab`: Navigate between fields
  - `Shift+Tab`: Navigate backwards
  - `Ctrl+A`: Select all text
  - `Ctrl+Z/Y`: Undo/Redo
- Visual indicators for required fields
- Clear error messages for validation

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality, limited HTML5 input types)

## Deprecated Properties

These properties are maintained for backward compatibility but should not be used:

| Property | Replacement |
|----------|-------------|
| Columns | Use CSS or Width property |
| Wrap | Always enabled for multi-line |

## Related Controls

- [UocNumericBox](UocNumericBox) - For numeric input
- [UocDateTimeControl](UocDateTimeControl) - For date/time input
- [UocDropDownList](UocDropDownList) - For predefined text choices
- [UocMarkdownArea](UocMarkdownArea) - For rich text editing

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding data bindings
- [Expressions](Expressions) - Using expressions in validations
- [Advanced Patterns](Advanced-Patterns) - Complex validation scenarios