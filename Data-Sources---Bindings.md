# Data Sources and Bindings

This comprehensive guide covers all data binding mechanisms in Identity Director, including binding syntax, data sources, path navigation, and advanced scenarios.

## 📋 Quick Reference

```xml
{Binding Source=<source>, Path=<path>}
```

All bindings in Identity Director are **automatically two-way** (read and write).

## Data Sources

### Core Sources Reference

| Source | Description | Common Paths | Usage |
|--------|-------------|--------------|-------|
| **object** | Current resource data | `DisplayName`, `AccountName`, `Manager` | Reading/writing resource attributes |
| **schema** | Attribute metadata | `[Attr].DisplayName`, `[Attr].Description` | Labels, validation rules |
| **rights** | User permissions | `[AttributeName]` | Permission-based visibility |
| **user** | Current logged-in user | `DisplayName`, `ObjectID` | Default values, context |
| **localization** | Localized values | `[AttributeName]` | Multi-language attributes |
| **syncruledatasource** | MV data (sync rules) | Any metaverse attribute | Sync rule configurations |
| **schemaLocConfig** | Locale configuration for language selection | `SupportedLanguageCode` | Language selector dropdowns |

## Detailed Source Documentation

### 1. Object Source
**Purpose**: Access current resource's attribute values

```xml
<!-- Simple attribute binding -->
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DisplayName}"/>

<!-- Multi-value attribute -->
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ProxyAddresses}"/>

<!-- Reference attribute navigation (read-only) -->
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Manager/DisplayName}"/>
<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Manager/Department/DisplayName}"/>
```

**Navigation Rules**:
- Use `/` to navigate through reference attributes
- Navigation is **read-only** - cannot update through paths
- Returns null if any part of the path is null

### 2. Schema Source
**Purpose**: Access attribute metadata and configuration

```xml
<!-- Display name from schema -->
<my:Control my:Caption="{Binding Source=schema, Path=FirstName.DisplayName}"/>

<!-- Description for tooltip -->
<my:Control my:Description="{Binding Source=schema, Path=Email.Description}"/>

<!-- Validation from schema -->
<my:Property my:Name="RegularExpression" 
             my:Value="{Binding Source=schema, Path=Email.StringRegex}"/>

<!-- Numeric constraints -->
<my:Property my:Name="MinValue" 
             my:Value="{Binding Source=schema, Path=Priority.IntegerValueMinimum}"/>
<my:Property my:Name="MaxValue" 
             my:Value="{Binding Source=schema, Path=Priority.IntegerValueMaximum}"/>

<!-- Localized allowed values for dropdowns -->
<my:Property my:Name="ItemSource" 
             my:Value="{Binding Source=schema, Path=Department.LocalizedAllowedValues}"/>
```

**Available Schema Properties**:
| Property | Type | Description |
|----------|------|-------------|
| DisplayName | String | Attribute display name |
| Description | String | Attribute description |
| DataType | String | Attribute data type |
| StringRegex | String | Validation regex pattern |
| IntegerValueMinimum | Integer | Min value for integers |
| IntegerValueMaximum | Integer | Max value for integers |
| LocalizedAllowedValues | Array | Allowed values with captions |
| Required | Boolean | Is attribute required |
| Multivalued | Boolean | Is multi-valued attribute |

### 3. Rights Source
**Purpose**: Check user permissions on attributes

```xml
<!-- Control visibility based on permissions -->
<my:Control my:RightsLevel="{Binding Source=rights, Path=Salary}"/>

<!-- Conditional display based on rights -->
<my:Control my:Visible="%EXP_{Binding Source=rights, Path=Salary} contains 'Read'_END%"/>
```

**Permission Values**:
- `Read` - Can view the attribute
- `Modify` - Can edit the attribute
- `Add` - Can add values (multi-value)
- `Remove` - Can remove values (multi-value)
- `Create` - Can set during creation

### 4. User Source
**Purpose**: Access current user's information

```xml
<!-- Default approver to current user -->
<my:Property my:Name="DefaultValue" my:Value="{Binding Source=user, Path=ObjectID}"/>

<!-- Show user's department -->
<my:Property my:Name="Text" my:Value="{Binding Source=user, Path=Department}"/>

<!-- Filter by user's location -->
<my:Property my:Name="Filter" 
             my:Value="/Person[City='{Binding Source=user, Path=City}']"/>
```

**Common User Attributes**:
- `ObjectID` - User's GUID
- `DisplayName` - User's display name
- `AccountName` - Login name
- `Department` - User's department
- `Manager` - User's manager reference
- `Email` - User's email address

### 5. Localization Source
**Purpose**: Multi-language attribute values

```xml
<!-- Localized description -->
<my:Property my:Name="Source" 
             my:Value="{Binding Source=localization, Path=Description}"/>

<!-- Localized display name -->
<my:Control my:Caption="{Binding Source=localization, Path=DisplayName}"/>
```

**Locale Selection Binding**:
```xml
<!-- Language selector dropdown -->
<my:Property my:Name="Source" 
             my:Value="{Binding Source=schemaLocConfig, Path=SupportedLanguageCode}"/>
```

### 6. SyncRuleDataSource
**Purpose**: Access metaverse attributes in sync rules

```xml
<!-- MV attribute binding -->
<my:Property my:Name="Source" 
             my:Value="{Binding Source=syncruledatasource, Path=employeeID}"/>

<!-- Calculated MV attribute -->
<my:Property my:Name="Source" 
             my:Value="{Binding Source=syncruledatasource, Path=displayName}"/>
```

## Advanced Binding Scenarios

### Nested Reference Navigation
```xml
<!-- Three-level navigation -->
<my:Property my:Name="Source" 
             my:Value="{Binding Source=object, Path=Manager/Manager/DisplayName}"/>

<!-- Department head's email -->
<my:Property my:Name="Source" 
             my:Value="{Binding Source=object, Path=Department/Owner/Email}"/>
```

### Combined Bindings in Expressions
```xml
<!-- Show if user is the owner -->
<my:Control my:Visible="%EXP_{Binding Source=object, Path=Owner} == 
                        {Binding Source=user, Path=ObjectID}_END%"/>

<!-- Enable if user manages the person -->
<my:Control my:Enabled="%EXP_{Binding Source=object, Path=Manager} == 
                        {Binding Source=user, Path=ObjectID}_END%"/>
```

### Dynamic Filter Bindings
```xml
<!-- Filter by current user's department -->
<my:Property my:Name="Filter" 
             my:Value="/Person[Department='{Binding Source=user, Path=Department}' 
                      and ObjectID!='{Binding Source=object, Path=ObjectID}']"/>
```

### Default Value Bindings
```xml
<!-- Default to user's manager -->
<my:Property my:Name="DefaultValue" 
             my:Value="{Binding Source=user, Path=Manager}"/>

<!-- Default to today + 30 days -->
<my:Property my:Name="DefaultValue" my:Value="%FromToday_30%"/>
```

## Binding in Different Contexts

### Control Captions and Descriptions
```xml
<!-- Always use schema bindings for consistency -->
<my:Control my:Caption="{Binding Source=schema, Path=AccountName.DisplayName}"
            my:Description="{Binding Source=schema, Path=AccountName.Description}"/>
```

### Validation Messages
```xml
<!-- Use schema for validation patterns -->
<my:Property my:Name="RegularExpression" 
             my:Value="{Binding Source=schema, Path=Email.StringRegex}"/>
<my:Property my:Name="RegularExpressionErrorMessage" 
             my:Value="{Binding Source=schema, Path=Email.Description}"/>
```

### Dynamic Lists
```xml
<!-- Dropdown from schema allowed values -->
<my:Property my:Name="ItemSource" 
             my:Value="{Binding Source=schema, Path=EmployeeType.LocalizedAllowedValues}"/>
<my:Property my:Name="ValuePath" my:Value="Value"/>
<my:Property my:Name="CaptionPath" my:Value="Caption"/>
```

### Identity Picker Filters
```xml
<!-- All users in same department -->
<my:Property my:Name="Filter" 
             my:Value="/Person[Department='{Binding Source=object, Path=Department}']"/>
```

## Performance Considerations

### High-Impact Bindings
| Binding Type | Impact | Reason | Mitigation |
|--------------|--------|--------|------------|
| Deep navigation (`A/B/C/D`) | High | Multiple server calls | Cache results, limit depth |
| Complex filters | High | Database queries | Use indexes, simplify filters |
| Large multi-value | Medium | Memory usage | Paginate, limit display |
| Schema bindings | Low | Cached locally | Use freely |

### Best Practices for Performance

✅ **DO**:
- Cache navigation results when possible
- Use schema bindings for static content
- Limit reference navigation to 2-3 levels
- Use specific filters rather than broad queries

❌ **DON'T**:
- Navigate through multi-value references
- Use complex expressions in frequently evaluated bindings
- Create circular reference navigations
- Bind to calculated attributes unnecessarily

## Troubleshooting Bindings

### Common Issues and Solutions

| Issue | Symptom | Solution |
|-------|---------|----------|
| **Binding returns null** | Empty control value | Check attribute exists, verify permissions |
| **Navigation fails** | Error or empty result | Ensure all parts of path exist, check for nulls |
| **Schema binding empty** | No caption/description | Verify attribute name spelling, check schema exists |
| **Rights binding not working** | Control always visible/hidden | Check MPRs, verify permission spelling |
| **User binding incorrect** | Wrong default value | Ensure user has the attribute, check authentication |

### Debugging Bindings

1. **Check Browser Console**:
   - F12 → Console tab
   - Look for binding errors
   - Check network tab for failed requests

2. **Verify Attribute Names**:
   ```xml
   <!-- Test with simple binding first -->
   <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DisplayName}"/>
   ```

3. **Test Permissions**:
   ```xml
   <!-- Add debug label to check rights -->
   <my:Control my:TypeName="UocLabel">
     <my:Properties>
       <my:Property my:Name="Text" 
                    my:Value="{Binding Source=rights, Path=YourAttribute}"/>
     </my:Properties>
   </my:Control>
   ```

## Special Binding Variables

### Environment Variables
These can be used alongside or instead of bindings:

| Variable | Description | Example |
|----------|-------------|---------|
| `%LoginID%` | Current user's ObjectID | Default approver |
| `%LoginDomain%` | User's domain | Domain filtering |
| `%Today%` | Current date | Date comparisons |
| `%ObjectID%` | Current resource ID | Self-references |
| `%FromToday_X%` | Date offset | Expiration dates |
| `%Attribute_Name%` | Any attribute value | Dynamic references |

### Combining with Bindings
```xml
<!-- Check if current user is owner -->
<my:Control my:Visible="%EXP_{Binding Source=object, Path=Owner} == '%LoginID%'_END%"/>

<!-- Set expiration based on employee type -->
<my:Property my:Name="DefaultValue" 
             my:Value="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor' 
                      ? '%FromToday_90%' : '%FromToday_365%'_END%"/>
```

## Binding Security

### Safe Bindings
- Schema bindings (read-only metadata)
- Rights bindings (permission checks)
- User bindings (current user context)

### Restricted Bindings
- Object bindings respect MPRs
- Navigation limited by reference permissions
- Filter results filtered by user rights

### Validation
- Always validate binding results
- Check for null before using values
- Sanitize user input in expressions

## Migration from MIM Portal

### RCDC to Identity Director Binding Changes

| RCDC Syntax | Identity Director | Notes |
|-------------|------------------|-------|
| `[//Target/DisplayName]` | `{Binding Source=object, Path=DisplayName}` | Simplified syntax |
| `[//Target/Manager/DisplayName]` | `{Binding Source=object, Path=Manager/DisplayName}` | Same navigation |
| `[//UniquenessValidator/...]` | Built into control properties | No separate validator |
| `[//Schema/DisplayName.DisplayName]` | `{Binding Source=schema, Path=DisplayName.DisplayName}` | Explicit schema source |

## Examples Gallery

### Complete Form with Various Bindings
```xml
<my:Control my:TypeName="UocTextBox" 
            my:Caption="{Binding Source=schema, Path=Email.DisplayName}"
            my:Description="{Binding Source=schema, Path=Email.Description}"
            my:RightsLevel="{Binding Source=rights, Path=Email}">
  <my:Properties>
    <!-- Data binding -->
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Email}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Email}"/>
    
    <!-- Schema validation -->
    <my:Property my:Name="RegularExpression" 
                 my:Value="{Binding Source=schema, Path=Email.StringRegex}"/>
    
    <!-- User context default -->
    <my:Property my:Name="DefaultValue" 
                 my:Value="{Binding Source=user, Path=Email}"/>
    
    <!-- Conditional requirement -->
    <my:Property my:Name="Required" 
                 my:Value="%EXP_{Binding Source=object, Path=EmployeeType} != 'Contractor'_END%"/>
  </my:Properties>
</my:Control>
```

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Property reference
- [Expressions](Expressions) - Using bindings in expressions
- [Environment Variables](Environment-Variables) - Special variables
- [Advanced Patterns](Advanced-Patterns) - Complex binding scenarios
- [Dialog Configuration Language](Dialog-Configuration-Language) - Complete XML reference