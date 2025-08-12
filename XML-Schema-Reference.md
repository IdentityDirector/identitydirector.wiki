# XML Schema Reference

This document provides the complete XML schema reference for Identity Director Dialog Configuration Language. It serves as the authoritative source for all XML elements, attributes, and their constraints.

## Schema Declaration

```xml
<?xml version="1.0" encoding="utf-8"?>
<my:ObjectControlConfiguration 
    xmlns:my="http://schemas.microsoft.com/2006/09/ResourceManagement"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://schemas.microsoft.com/2006/09/ResourceManagement 
                        ResourceManagement.xsd">
```

## Element Hierarchy

```
ObjectControlConfiguration (root)
├── Panel (1..1)
│   └── Grouping (1..n)
│       ├── Control (0..n)
│       │   ├── Properties (0..1)
│       │   │   └── Property (0..n)
│       │   └── Options (0..1)
│       │       └── Option (0..n)
│       └── Grouping (0..n) [nested groupings allowed]
```

## Element Reference

### ObjectControlConfiguration

Root element for all dialog configurations.

| Attribute | Required | Type | Description |
|-----------|----------|------|-------------|
| xmlns:my | Yes | URI | Namespace declaration: `http://schemas.microsoft.com/2006/09/ResourceManagement` |

### Panel

Container for all groupings. Each configuration must have exactly one Panel.

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:AutoValidate | No | Boolean | false | Enable automatic validation |
| my:Caption | No | String | - | Panel caption (rarely used) |

### Grouping

Logical section that contains controls or other groupings.

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:Name | Yes | String | - | Unique identifier for the grouping |
| my:Caption | No | String | - | Display caption (tab title) |
| my:Description | No | String | - | Tooltip/description text |
| my:Enabled | No | String/Expression | true | Enable/disable entire grouping |
| my:Visible | No | String/Expression | true | Show/hide grouping |
| my:IsHeader | No | Boolean | false | Display as page header |
| my:IsSummary | No | Boolean | false | Display as summary section |
| my:ExpandArea | No | Boolean | false | Use full width |

#### Valid Expression Values
- Static: `"true"` or `"false"`
- Binding: `"{Binding Source=object, Path=IsActive}"`
- Expression: `"%EXP_{Binding Source=object, Path=Status} == 'Active'_END%"`

### Control

Individual UI element for display or data entry.

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Control type (e.g., UocTextBox) |
| my:Name | No | String | - | Control identifier |
| my:Caption | No | String/Binding | - | Display label |
| my:Description | No | String/Binding | - | Tooltip text |
| my:Hint | No | String/Binding | - | Help text below control |
| my:Enabled | No | String/Expression | true | Enable/disable control |
| my:Visible | No | String/Expression | true | Show/hide control |
| my:RightsLevel | No | Binding | - | Permission binding |
| my:ExpandArea | No | Boolean | false | Use full width |

### Properties

Container for control-specific properties.

| Attribute | Required | Type | Description |
|-----------|----------|------|-------------|
| - | - | - | No attributes, container only |

### Property

Individual property setting for a control.

| Attribute | Required | Type | Description |
|-----------|----------|------|-------------|
| my:Name | Yes | String | Property name |
| my:Value | Yes | String/Binding/Expression | Property value |

### Options

Container for selection control options (dropdowns, radio buttons).

| Attribute | Required | Type | Description |
|-----------|----------|------|-------------|
| - | - | - | No attributes, container only |

### Option

Individual option for selection controls.

| Attribute | Required | Type | Description |
|-----------|----------|------|-------------|
| my:Caption | Yes | String/Binding | Display text |
| my:Value | Yes | String/Binding | Option value |

## Control Type Reference

### Input Controls

| TypeName | Description | Category |
|----------|-------------|----------|
| UocTextBox | Single/multi-line text input | Basic Input |
| UocNumericBox | Integer number input | Basic Input |
| UocCheckBox | Boolean checkbox | Basic Input |
| UocDateTimeControl | Date and/or time picker | Basic Input |
| UocSlider | Numeric value slider | Basic Input |

### Selection Controls

| TypeName | Description | Category |
|----------|-------------|----------|
| UocDropDownList | Single selection dropdown | Selection |
| UocMultiSelect | Multiple selection list | Selection |
| UocRadioButtonList | Radio button group | Selection |
| UocSimpleRadioButton | Simple radio buttons | Selection |

### Reference Controls

| TypeName | Description | Category |
|----------|-------------|----------|
| UocIdentityPicker | Resource reference selector | Reference |
| UocListView | List of resources with filtering | Reference |

### Display Controls

| TypeName | Description | Category |
|----------|-------------|----------|
| UocLabel | Read-only text display | Display |
| UocCaptionControl | Header/caption text | Display |
| UocHyperLink | Clickable link | Display |
| UocPictureBox | Image display | Display |
| UocMarkdownArea | Markdown rendered content | Display |
| UocHtmlSummary | HTML summary view | Display |

### Advanced Controls

| TypeName | Description | Category |
|----------|-------------|----------|
| UocCommonMultiValueControl | Multi-value string editor | Advanced |
| UocFilterBuilder | XPath filter builder | Advanced |
| UocProcessDesigner | Workflow designer | Advanced |
| UocColorPicker | Color selection | Advanced |
| UocIcon | Icon selector/display | Advanced |
| UocData | Raw data display/edit | Advanced |

### File Controls

| TypeName | Description | Category |
|----------|-------------|----------|
| UocFileUpload | File upload interface | File |
| UocFileDownload | File download link | File |

### Specialized Controls

| TypeName | Description | Category |
|----------|-------------|----------|
| UocActionBar | Action buttons | Specialized |
| UocRequestSummary | Request details display | Specialized |
| UocSummary | Resource summary | Specialized |
| UocModuleSync | Module synchronization | Specialized |

### Synchronization Engine Controls

| TypeName | Description | Category |
|----------|-------------|----------|
| UocAttributeFlowControl | Attribute flow mapping | Sync Engine |
| UocConnectedSystemScopeControl | Connected system config | Sync Engine |
| UocSyncRuleParameterControl | Sync rule parameters | Sync Engine |
| UocRelationshipCriteriaControl | Relationship criteria | Sync Engine |
| UocInboundAttributeFlowControl | Inbound attribute flow | Sync Engine |
| UocOutboundAttributeFlowControl | Outbound attribute flow | Sync Engine |
| UocInitialAttributeFlowControl | Initial attribute flow | Sync Engine |
| UocOutboundScopeFilterControl | Outbound scope filter | Sync Engine |

## Common Property Reference

### Universal Properties (All Controls)

| Property Name | Type | Required | Default | Description |
|---------------|------|----------|---------|-------------|
| Enabled | Boolean/Expression | No | true | Enable/disable control |
| Visible | Boolean/Expression | No | true | Show/hide control |
| ReadOnly | Boolean | No | false | Make control read-only |
| Required | Boolean | No | false | Mark field as required |

### Data Binding Properties

| Property Name | Type | Required | Description |
|---------------|------|----------|-------------|
| Source | Binding | No* | Data source binding |
| Target | Binding | No* | Data target binding |
| Text | Binding | No* | Combined source/target (UocTextBox) |
| DefaultValue | String/Binding/Variable | No | Default value |

*Note: Either Source/Target or Text (for UocTextBox) is typically required

### Validation Properties

| Property Name | Type | Applies To | Description |
|---------------|------|------------|-------------|
| RegularExpression | String | UocTextBox | Regex pattern for validation |
| RegularExpressionErrorMessage | String | UocTextBox | Error message for regex failure |
| MaxLength | Integer | UocTextBox | Maximum character length |
| UniquenessValidationXPath | String | UocTextBox | XPath for uniqueness check |
| UniquenessErrorMessage | String | UocTextBox | Error for non-unique value |
| MinValue | Integer/Date | UocNumericBox, UocDateTimeControl | Minimum allowed value |
| MaxValue | Integer/Date | UocNumericBox, UocDateTimeControl | Maximum allowed value |

## Binding Syntax

### Binding Sources

| Source | Description | Example |
|--------|-------------|---------|
| object | Current resource | `{Binding Source=object, Path=DisplayName}` |
| schema | Attribute metadata | `{Binding Source=schema, Path=DisplayName.DisplayName}` |
| rights | User permissions | `{Binding Source=rights, Path=DisplayName}` |
| user | Current user | `{Binding Source=user, Path=Department}` |
| localization | Localized values | `{Binding Source=localization, Path=Description}` |
| syncruledatasource | Sync rule data | `{Binding Source=syncruledatasource, Path=AttributeName}` |

### Path Syntax

| Pattern | Description | Example |
|---------|-------------|---------|
| AttributeName | Direct attribute | `Path=DisplayName` |
| Attribute.Property | Schema property | `Path=DisplayName.Required` |
| Attribute/Attribute | Reference navigation | `Path=Manager/DisplayName` |
| Attribute[Index] | Array index | `Path=ProxyAddresses[0]` |

## Expression Syntax

### Expression Markers
```xml
%EXP_[expression]_END%
```

### Operators

| Operator | Description | Example |
|----------|-------------|---------|
| == | Equals | `{Binding} == 'Value'` |
| != | Not equals | `{Binding} != null` |
| AND | Logical AND | `{Binding1} == 'A' AND {Binding2} == 'B'` |
| OR | Logical OR | `{Binding1} == 'A' OR {Binding1} == 'B'` |
| ! | Logical NOT | `!{Binding}` |
| + | Concatenation | `{Binding1} + ' ' + {Binding2}` |
| < | Less than | `{Binding} < 100` |
| > | Greater than | `{Binding} > 0` |
| <= | Less than or equal | `{Binding} <= 100` |
| >= | Greater than or equal | `{Binding} >= 0` |

### Special Expression Types

| Type | Syntax | Description |
|------|--------|-------------|
| MUSTAPPLY | `%EXP_MUSTAPPLY_[expression]_END%` | Returns null if any part is null |
| FILTER | `%FILTER_{Binding}_END%` | Wraps with filter XML |
| SYMBOL | `%SYMBOL_[name]_END%` | References localized symbol |
| SCHEMAOBJECTS | `%SCHEMAOBJECTS_{Binding}_END%` | Gets schema objects |

## Environment Variables

| Variable | Description | Type |
|----------|-------------|------|
| %LoginID% | Current user's ObjectID | GUID |
| %LoginDomain% | User's domain | String |
| %Today% | Today's date | DateTime |
| %ObjectID% | Current resource ID | GUID |
| %FromToday_X% | Date X days from today | DateTime |
| %Attribute_Name% | Attribute value | Varies |

## Validation Rules

### Schema Validation

1. **Well-formed XML**: Must be valid XML syntax
2. **Namespace**: Must declare ResourceManagement namespace
3. **Required Elements**: Must have ObjectControlConfiguration > Panel > Grouping
4. **Unique Names**: Grouping and Control names should be unique within scope

### Business Rules

1. **Control Types**: TypeName must be valid control type
2. **Binding Syntax**: Bindings must follow {Binding Source=X, Path=Y} format
3. **Expression Syntax**: Expressions must be wrapped with %EXP_ and _END%
4. **Property Names**: Must match control's supported properties
5. **Option Requirements**: Selection controls need Options with Option elements

### Cross-Element Dependencies

1. **RightsLevel**: Should reference valid attribute in rights source
2. **Schema Bindings**: Referenced attributes must exist in schema
3. **Reference Navigation**: Parent attribute must be reference type
4. **Validation Properties**: RegularExpression requires RegularExpressionErrorMessage

## Version Compatibility

| Feature | Version | Notes |
|---------|---------|-------|
| Core XML Structure | 1.0+ | Base compatibility |
| Expression Engine | 1.0+ | Basic expressions |
| MUSTAPPLY Expression | 1.2+ | Null-safe concatenation |
| Filter Expressions | 1.1+ | Dynamic filters |
| Schema Objects | 1.3+ | Schema references |
| Multi-level References | 1.2+ | Path/Path navigation |
| Localization Binding | 1.4+ | Multi-language support |

## XML Character Escaping

| Character | Escape Sequence | Usage |
|-----------|----------------|-------|
| < | `&lt;` | Less than comparisons |
| > | `&gt;` | Greater than comparisons |
| & | `&amp;` | Logical AND in XML |
| " | `&quot;` | Quotes in attributes |
| ' | `&apos;` | Apostrophes in attributes |

## Complete Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<my:ObjectControlConfiguration xmlns:my="http://schemas.microsoft.com/2006/09/ResourceManagement">
  <my:Panel>
    <!-- Header Grouping -->
    <my:Grouping my:Name="Header" my:IsHeader="true">
      <my:Control my:TypeName="UocCaptionControl" my:Name="HeaderCaption">
        <my:Properties>
          <my:Property my:Name="Source" 
                       my:Value="{Binding Source=object, Path=DisplayName}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
    
    <!-- Main Content Grouping -->
    <my:Grouping my:Name="BasicInfo" 
                 my:Caption="Basic Information"
                 my:Description="Core user attributes">
      
      <!-- Text Input with Validation -->
      <my:Control my:TypeName="UocTextBox" 
                  my:Name="Email"
                  my:Caption="Email Address"
                  my:Description="User's primary email"
                  my:RightsLevel="{Binding Source=rights, Path=Email}">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="RegularExpression" 
                       my:Value="^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"/>
          <my:Property my:Name="RegularExpressionErrorMessage" 
                       my:Value="Invalid email format"/>
          <my:Property my:Name="Source" 
                       my:Value="{Binding Source=object, Path=Email}"/>
          <my:Property my:Name="Target" 
                       my:Value="{Binding Source=object, Path=Email}"/>
        </my:Properties>
      </my:Control>
      
      <!-- Dropdown with Options -->
      <my:Control my:TypeName="UocDropDownList" 
                  my:Name="Department"
                  my:Caption="{Binding Source=schema, Path=Department.DisplayName}"
                  my:RightsLevel="{Binding Source=rights, Path=Department}">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Source" 
                       my:Value="{Binding Source=object, Path=Department}"/>
          <my:Property my:Name="Target" 
                       my:Value="{Binding Source=object, Path=Department}"/>
        </my:Properties>
        <my:Options>
          <my:Option my:Caption="Sales" my:Value="Sales"/>
          <my:Option my:Caption="Marketing" my:Value="Marketing"/>
          <my:Option my:Caption="Engineering" my:Value="Engineering"/>
        </my:Options>
      </my:Control>
      
      <!-- Conditional Control -->
      <my:Control my:TypeName="UocDateTimeControl" 
                  my:Name="ContractEnd"
                  my:Caption="Contract End Date"
                  my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor'_END%"
                  my:RightsLevel="{Binding Source=rights, Path=ContractEndDate}">
        <my:Properties>
          <my:Property my:Name="DateTimeFormat" my:Value="Date"/>
          <my:Property my:Name="DefaultValue" my:Value="%FromToday_90%"/>
          <my:Property my:Name="Source" 
                       my:Value="{Binding Source=object, Path=ContractEndDate}"/>
          <my:Property my:Name="Target" 
                       my:Value="{Binding Source=object, Path=ContractEndDate}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

## Validation Best Practices

1. **Always validate XML** before deploying
2. **Test expressions** with various data states
3. **Check permission bindings** with different user roles
4. **Verify required fields** have appropriate validation
5. **Test with null values** for all bindings
6. **Escape special characters** properly
7. **Use schema bindings** for consistency
8. **Document custom properties** for maintenance

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Detailed property reference
- [Dialog Configuration Language](Dialog-Configuration-Language) - Configuration overview
- [Advanced Patterns](Advanced-Patterns) - Complex implementations
- [Frontend Architecture](Frontend-Architecture) - Technical deep dive