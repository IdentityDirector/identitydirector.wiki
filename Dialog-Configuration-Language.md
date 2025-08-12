# Dialog Configuration Language

The Dialog Configuration Language is an XML-based system that defines the user interface for Identity Director forms. It provides a flexible, metadata-driven approach to creating dynamic forms without code changes.

## Overview

Dialog configurations are stored as XML in the `UIConfiguration` attribute of ViewConfiguration objects in the MIM Service. Identity Director parses these configurations to dynamically generate Angular-based forms with full data binding, validation, and permission integration.

## XML Structure

Every dialog configuration follows this hierarchical structure:

```xml
<?xml version="1.0" encoding="utf-8"?>
<my:ObjectControlConfiguration xmlns:my="http://schemas.microsoft.com/2006/09/ResourceManagement">
  <my:Panel>
    <my:Grouping my:Name="BasicInfo" 
                 my:Caption="Basic Information" 
                 my:Visible="true" 
                 my:Enabled="true">
      <my:Control my:TypeName="UocTextBox" 
                  my:Name="DisplayName" 
                  my:Caption="{Binding Source=schema, Path=DisplayName.DisplayName}"
                  my:RightsLevel="{Binding Source=rights, Path=DisplayName}">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DisplayName}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=DisplayName}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

## Core Components

### Panel
The root container that holds all groupings. Each configuration must have exactly one Panel element.

### Groupings
Logical sections that organize controls. Groupings can be:
- **Tabs**: Standard groupings become tabs in the UI
- **Headers**: Special groupings with `my:IsHeader="true"` display as page headers
- **Summaries**: Groupings with `my:IsSummary="true"` show resource summaries

### Controls
Individual UI elements that display or edit data. Each control has:
- **Type**: Specified by `my:TypeName` (e.g., UocTextBox, UocCheckBox)
- **Attributes**: Configuration like Caption, Description, Visibility
- **Properties**: Control-specific settings and data bindings
- **Options**: For selection controls (dropdowns, radio buttons)

## Data Binding

The binding system connects UI controls to backend data using the syntax:
```
{Binding Source=source, Path=path}
```

### Available Sources

| Source | Description | Example Paths |
|--------|-------------|---------------|
| `object` | Current resource data | `DisplayName`, `AccountName`, `Manager/DisplayName` |
| `schema` | Attribute metadata | `DisplayName.DisplayName`, `AccountName.Description` |
| `rights` | User permissions | `DisplayName` (returns permission array) |
| `user` | Current user context | `DisplayName`, `ObjectID` |
| `localization` | Localized values | `DisplayName` (for multi-language attributes) |
| `syncruledatasource` | Sync rule MV data | Any metaverse attribute |

### Binding Examples

```xml
<!-- Simple attribute binding -->
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=FirstName}"/>

<!-- Schema caption binding -->
<my:Control my:Caption="{Binding Source=schema, Path=FirstName.DisplayName}"/>

<!-- Permission-based rights -->
<my:Control my:RightsLevel="{Binding Source=rights, Path=FirstName}"/>

<!-- Reference attribute navigation -->
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Manager/DisplayName}"/>

<!-- Current user context -->
<my:Property my:Name="DefaultValue" my:Value="{Binding Source=user, Path=DisplayName}"/>
```

## Expressions

Complex logic can be embedded using expressions:

### Expression Syntax
```xml
<my:Property my:Name="Visible" my:Value="%EXP_[expression]_END%"/>
```

### Expression Types

1. **Comparison Expressions**
   ```xml
   <!-- Show control only if Status equals 'Active' -->
   <my:Control my:Visible="%EXP_{Binding Source=object, Path=Status} = 'Active'_END%"/>
   ```

2. **Boolean Logic**
   ```xml
   <!-- Show if user is member of HR group OR is a manager -->
   <my:Control my:Visible="%EXP_{Binding Source=user, Path=Department} = 'HR' || 
                           {Binding Source=object, Path=IsManager} = true_END%"/>
   ```

3. **Null Checks**
   ```xml
   <!-- Enable only if Manager is assigned -->
   <my:Control my:Enabled="%EXP_{Binding Source=object, Path=Manager} != null_END%"/>
   ```

## Environment Variables

Dynamic values can be inserted using environment variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `%LoginID%` | Current user's ObjectID | Default approver assignment |
| `%LoginDomain%` | User's domain | Domain-specific filtering |
| `%Today%` | Current date | Date comparisons |
| `%ObjectID%` | Current resource ID | Self-references |
| `%FromToday_N%` | Date offset from today | `%FromToday_30%` (30 days from now) |
| `%Attribute_Name%` | Any attribute value | `%Attribute_Department%` |

### Usage Example
```xml
<!-- Set default approver to current user -->
<my:Property my:Name="DefaultValue" my:Value="%LoginID%"/>

<!-- Set expiration date to 90 days from today -->
<my:Property my:Name="DefaultValue" my:Value="%FromToday_90%"/>
```

## Conditional Logic

### Dynamic Visibility
Controls can be shown/hidden based on conditions:

```xml
<!-- Show only for Contractors -->
<my:Control my:TypeName="UocDateTimeControl"
            my:Caption="Contract End Date"
            my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} = 'Contractor'_END%">
  <!-- Control properties -->
</my:Control>
```

### Dynamic Enablement
Controls can be enabled/disabled dynamically:

```xml
<!-- Enable editing only if user is owner -->
<my:Control my:TypeName="UocTextBox"
            my:Caption="Notes"
            my:Enabled="%EXP_{Binding Source=object, Path=Owner} = '%LoginID%'_END%">
  <!-- Control properties -->
</my:Control>
```

### Cascading Dependencies
One control's value can affect another:

```xml
<!-- Country selection -->
<my:Control my:TypeName="UocDropDownList" my:Name="Country">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Country}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Country}"/>
  </my:Properties>
</my:Control>

<!-- State dropdown - only visible when Country is selected -->
<my:Control my:TypeName="UocDropDownList" 
            my:Name="State"
            my:Visible="%EXP_{Binding Source=object, Path=Country} != null_END%">
  <my:Properties>
    <!-- Filter states based on selected country -->
    <my:Property my:Name="ItemSource" 
                 my:Value="%FILTER_{Binding Source=object, Path=Country}_END%"/>
  </my:Properties>
</my:Control>
```

## Localization

Multi-language support through symbols and localized resources:

### Symbol Definition
```xml
<!-- Reference a localized symbol -->
<my:Control my:Caption="%SYMBOL_UserDetailsCaption_END%"/>
```

### Localized Attribute Binding
```xml
<!-- Bind to localized version of attribute -->
<my:Property my:Name="Source" my:Value="{Binding Source=localization, Path=Description}"/>
```

## Validation

Built-in validation support at the control level:

```xml
<my:Control my:TypeName="UocTextBox" my:Name="Email">
  <my:Properties>
    <!-- Required field -->
    <my:Property my:Name="Required" my:Value="true"/>
    
    <!-- Email format validation -->
    <my:Property my:Name="RegularExpression" 
                 my:Value="^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Please enter a valid email address"/>
    
    <!-- Uniqueness validation -->
    <my:Property my:Name="UniquenessValidationXPath" 
                 my:Value="/Person[Email='%VALUE%']"/>
    <my:Property my:Name="UniquenessErrorMessage" 
                 my:Value="This email address is already in use"/>
  </my:Properties>
</my:Control>
```

## Permissions

Controls respect MIM permissions through the `RightsLevel` attribute:

```xml
<!-- Control only visible/editable based on permissions -->
<my:Control my:RightsLevel="{Binding Source=rights, Path=Salary}">
  <!-- User must have permissions on Salary attribute -->
</my:Control>
```

Permission levels:
- **Read**: View the control
- **Modify**: Edit the control value
- **Add**: Add values (multi-value)
- **Remove**: Remove values (multi-value)

## Advanced Features

### Filter Expressions
Generate dynamic XPath filters:

```xml
<my:Property my:Name="Filter" 
             my:Value="%FILTER_{Binding Source=object, Path=Department}_END%"/>
```

### Schema Object Lists
Populate controls with schema information:

```xml
<my:Property my:Name="ItemSource" 
             my:Value="%SCHEMAOBJECTS_{Binding Source=schema, Path=ObjectTypes}_END%"/>
```

### Custom Default Values
Set intelligent defaults:

```xml
<!-- Generate unique account name -->
<my:Property my:Name="DefaultValue" 
             my:Value="%EXP_{Binding Source=object, Path=FirstName}.substring(0,1) + 
                      {Binding Source=object, Path=LastName}_END%"/>
```

## Best Practices

1. **Use Schema Bindings** for captions and descriptions to maintain consistency
2. **Always Set RightsLevel** to respect MIM permissions
3. **Implement Validation** at the control level for better user experience
4. **Use Conditional Logic Sparingly** to maintain form performance
5. **Test with Different Permission Sets** to ensure proper access control
6. **Leverage Environment Variables** for dynamic defaults
7. **Group Related Controls** in logical groupings for better organization

## Next Steps

- [Controls Reference](Controls) - Detailed control documentation
- [Expressions](Expressions) - Advanced expression syntax
- [Environment Variables](Environment-Variables) - Complete variable reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Binding deep dive
- [Panel Configuration](Panel) - Panel-specific options
- [Groupings](Groupings) - Grouping configuration details