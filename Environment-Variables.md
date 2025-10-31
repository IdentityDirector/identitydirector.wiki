# Environment Variables

Environment variables provide dynamic values that are resolved at runtime in Identity Director forms. They can be used in expressions, properties, default values, and any place where dynamic content is needed.

## Variable Reference

### Core Variables

| Variable | Description | Example Usage | Return Type | Description |
|----------|-------------|---------------|-------------|-------------|
| `%LoginID%` | Current logged in user's ObjectID (GUID) | Setting default approver | String (GUID) | |
| `%LoginDomain%` | Current user's domain | Domain-specific logic | String | |
| `%Today%` | Today's date at midnight | Date comparisons | DateTime | |
| `%ObjectID%` | Current resource's ObjectID | Self-references | String (GUID) | This will resolve to %LoginID% when used outside of RCDC's, inside of RCDC's it will resolve to the target object. |

### Date Offset Variables

| Variable | Description | Example Usage | Return Type |
|----------|-------------|---------------|-------------|
| `%FromToday_X%` | Date X days from today | Expiration dates | DateTime |
| `%FromToday_-X%` | Date X days ago | Historical comparisons | DateTime |

Examples:
- `%FromToday_30%` - 30 days in the future
- `%FromToday_90%` - 90 days in the future
- `%FromToday_-7%` - 7 days ago
- `%FromToday_365%` - One year from today

### Attribute Variables

| Variable | Description | Example Usage | Return Type |
|----------|-------------|---------------|-------------|
| `%Attribute_Name%` | Value of specified attribute | Dynamic references | Varies by attribute |

Examples:
- `%Attribute_Department%` - Current resource's Department value
- `%Attribute_Manager%` - Current resource's Manager reference
- `%Attribute_AccountName%` - Current resource's AccountName

## Usage Contexts

Environment variables can be used in multiple contexts within dialog configurations:

### 1. Default Values

Set intelligent defaults based on context:

```xml
<!-- Set current user as default approver -->
<my:Property my:Name="DefaultValue" my:Value="%LoginID%"/>

<!-- Set expiration date 90 days from today -->
<my:Property my:Name="DefaultValue" my:Value="%FromToday_90%"/>

<!-- Copy department from current resource -->
<my:Property my:Name="DefaultValue" my:Value="%Attribute_Department%"/>
```

### 2. Within Expressions

Combine with expression logic:

```xml
<!-- Check if current user is the owner -->
<my:Control my:Visible="%EXP_{Binding Source=object, Path=Owner} == '%LoginID%'_END%">
  <!-- Control properties -->
</my:Control>

<!-- Check if date is in the future -->
<my:Control my:Enabled="%EXP_{Binding Source=object, Path=ExpirationDate} > '%Today%'_END%">
  <!-- Control properties -->
</my:Control>

<!-- Compare with attribute value -->
<my:Control my:Visible="%EXP_{Binding Source=object, Path=ApprovalLevel} > '%Attribute_DefaultApprovalLevel%'_END%">
  <!-- Control properties -->
</my:Control>
```

### 3. Filter Building

Create dynamic filters:

```xml
<!-- Filter for current user's direct reports -->
<my:Property my:Name="Filter" 
             my:Value="/Person[Manager='%LoginID%']"/>

<!-- Filter based on current resource's department -->
<my:Property my:Name="Filter" 
             my:Value="/Person[Department='%Attribute_Department%']"/>
```

## Common Patterns

### User Context Patterns

```xml
<!-- Show edit button only for resource owner -->
<my:Control my:TypeName="UocActionBar"
            my:Caption="Edit"
            my:Visible="%EXP_{Binding Source=object, Path=Owner} == '%LoginID%'_END%">
  <my:Properties>
    <!-- Action bar properties -->
  </my:Properties>
</my:Control>

<!-- Default requester to current user -->
<my:Control my:TypeName="UocIdentityPicker"
            my:Caption="Requester">
  <my:Properties>
    <my:Property my:Name="DefaultValue" my:Value="%LoginID%"/>
  </my:Properties>
</my:Control>

<!-- Filter resources by current user's domain -->
<my:Control my:TypeName="UocListView">
  <my:Properties>
    <my:Property my:Name="ListFilter" 
                 my:Value="/Person[Domain='%LoginDomain%']"/>
  </my:Properties>
</my:Control>
```

### Date Management Patterns

```xml
<!-- Contract end date (90 days default for contractors) -->
<my:Control my:TypeName="UocDateTimeControl"
            my:Caption="Contract End Date">
  <my:Properties>
    <my:Property my:Name="DefaultValue" 
                 my:Value="%FromToday_90%"/>
  </my:Properties>
</my:Control>

<!-- Show warning for expiring items -->
<my:Control my:TypeName="UocLabel"
            my:Caption="⚠️ Expiration Warning"
            my:Visible="%EXP_{Binding Source=object, Path=ExpirationDate} < '%FromToday_30%' AND 
                        {Binding Source=object, Path=ExpirationDate} > '%Today%'_END%">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="This item expires within 30 days"/>
  </my:Properties>
</my:Control>

<!-- Temporary access (30 days from today) -->
<my:Control my:TypeName="UocDateTimeControl"
            my:Caption="Access Until">
  <my:Properties>
    <my:Property my:Name="DefaultValue" my:Value="%FromToday_30%"/>
    <my:Property my:Name="MinValue" my:Value="%Today%"/>
    <my:Property my:Name="MaxValue" my:Value="%FromToday_365%"/>
  </my:Properties>
</my:Control>
```

### Attribute Reference Patterns

```xml
<!-- Copy manager from another resource -->
<my:Control my:TypeName="UocIdentityPicker"
            my:Caption="Approval Manager">
  <my:Properties>
    <my:Property my:Name="DefaultValue" my:Value="%Attribute_Manager%"/>
  </my:Properties>
</my:Control>

<!-- Inherit department -->
<my:Control my:TypeName="UocTextBox"
            my:Caption="Department">
  <my:Properties>
    <my:Property my:Name="DefaultValue" my:Value="%Attribute_Department%"/>
  </my:Properties>
</my:Control>

<!-- Filter by current resource type -->
<my:Control my:TypeName="UocListView">
  <my:Properties>
    <my:Property my:Name="ListFilter" 
                 my:Value="/%Attribute_ObjectType%[Creator='%LoginID%']"/>
  </my:Properties>
</my:Control>
```

### Performance Impact

- **LoginID/LoginDomain**: Cached, minimal impact
- **Today/FromToday**: Calculated once per form load
- **Attribute_X**: Requires attribute lookup, use sparingly
- **ObjectID**: Cached, minimal impact


## Debugging Tips

### Testing Variable Resolution

```xml
<!-- Display resolved variable value -->
<my:Control my:TypeName="UocLabel" my:Caption="Debug: Login ID">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="%LoginID%"/>
  </my:Properties>
</my:Control>

<!-- Show calculated date -->
<my:Control my:TypeName="UocLabel" my:Caption="Debug: 30 Days From Today">
  <my:Properties>
    <my:Property my:Name="Text" my:Value="%FromToday_30%"/>
  </my:Properties>
</my:Control>
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Variable not resolving | Syntax error | Check % markers and spelling |
| Attribute_X returns null | Attribute doesn't exist | Verify attribute name |
| Date comparison fails | Type mismatch | Use proper date comparison |
| Filter returns no results | Invalid GUID format | Check LoginID format |

## Best Practices

1. **Cache Attribute Variables**: Don't repeatedly use %Attribute_X% in complex expressions
4. **Use Appropriate Types**: Ensure variable types match expected control values
5. **Test with Different Users**: Variables resolve differently per user context

## Next Steps

- [Expressions](Expressions) - Using variables in expressions
- [Data Sources and Bindings](Data-Sources---Bindings) - Data binding patterns
- [Dialog Configuration Language](Dialog-Configuration-Language) - Complete XML reference