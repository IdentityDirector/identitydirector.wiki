# UocFilterBuilder

The filter builder control provides a graphical interface for creating XPath filters without requiring direct XPath syntax knowledge. It's essential for defining membership rules, search criteria, and resource scopes in sets, groups, and management policies.

## Overview

The UocFilterBuilder offers:
- **Visual Query Builder**: Create complex XPath filters graphically
- **Nested Conditions**: Support for AND/OR logic with grouping
- **Type-Aware**: Filter attributes based on object types
- **Validation**: Real-time syntax and logic validation
- **Preview**: Test filters before applying
- **Template Support**: Save and reuse common filters
- **Expression Builder**: Advanced conditions with functions

> **Important**: When used in Sets or Groups, the filter must be wrapped using the expression `%FILTER_{Binding Source=object, Path=Filter}_END%` for FIM Service compatibility.

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocFilterBuilder" |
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
| **Source** | Binding | Yes | - | Data source for filter value |
| **Target** | Binding | Yes | - | Data target for saving filter |
| **Required** | Boolean | No | false | Makes filter mandatory |
| **ReadOnly** | Boolean | No | false | Disables editing |
| **DefaultValue** | String | No | - | Initial filter expression |

### Configuration Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **PermittedObjectTypes** | String | No | All | Comma-separated list of allowed resource types |
| **PermittedAttributeTypes** | String | No | All | Comma-separated list of allowed attributes |
| **AllEligibleResourcesFilterOption** | Boolean | No | false | Show "All eligible resources" option |
| **ShowAdvancedView** | Boolean | No | false | Display advanced XPath editor |
| **AllowCustomXPath** | Boolean | No | false | Allow manual XPath editing |
| **MaxDepth** | Integer | No | 5 | Maximum nesting level for conditions |

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ShowPreview** | Boolean | No | false | Display filter preview panel |
| **CompactMode** | Boolean | No | false | Use compact display layout |
| **ShowSuggestions** | Boolean | No | true | Display attribute suggestions |
| **ExpandByDefault** | Boolean | No | false | Expand all conditions initially |

## Usage Examples

### Basic Filter Builder

```xml
<my:Control my:TypeName="UocFilterBuilder" 
            my:Name="MembershipFilter"
            my:Caption="{Binding Source=schema, Path=Filter.DisplayName}"
            my:Description="{Binding Source=schema, Path=Filter.Description}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Filter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Filter}"/>
  </my:Properties>
</my:Control>
```

### Group Membership Filter

```xml
<my:Control my:TypeName="UocFilterBuilder" 
            my:Name="GroupFilter"
            my:Caption="Group Membership Criteria">
  <my:Properties>
    <my:Property my:Name="PermittedObjectTypes" my:Value="Person,User,Group"/>
    <my:Property my:Name="AllEligibleResourcesFilterOption" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Filter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Filter}"/>
  </my:Properties>
</my:Control>
```

### Set Definition with Restricted Attributes

```xml
<my:Control my:TypeName="UocFilterBuilder" 
            my:Name="SetFilter"
            my:Caption="Set Membership Filter">
  <my:Properties>
    <my:Property my:Name="PermittedObjectTypes" my:Value="Person"/>
    <my:Property my:Name="PermittedAttributeTypes" 
                 my:Value="Department,JobTitle,EmployeeType,Manager,City"/>
    <my:Property my:Name="ShowPreview" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Filter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Filter}"/>
  </my:Properties>
</my:Control>
```

### Advanced Filter with Custom XPath

```xml
<my:Control my:TypeName="UocFilterBuilder" 
            my:Name="AdvancedFilter"
            my:Caption="Advanced Search Filter">
  <my:Properties>
    <my:Property my:Name="ShowAdvancedView" my:Value="true"/>
    <my:Property my:Name="AllowCustomXPath" my:Value="true"/>
    <my:Property my:Name="MaxDepth" my:Value="10"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=SearchFilter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=SearchFilter}"/>
  </my:Properties>
</my:Control>
```

### Management Policy Rule Filter

```xml
<my:Control my:TypeName="UocFilterBuilder" 
            my:Name="PolicyFilter"
            my:Caption="Policy Target Resources">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="PermittedObjectTypes" 
                 my:Value="Person,Group,Computer,Application"/>
    <my:Property my:Name="CompactMode" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ResourceFilter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ResourceFilter}"/>
  </my:Properties>
</my:Control>
```

### Dynamic Set with All Eligible Resources

```xml
<my:Control my:TypeName="UocFilterBuilder" 
            my:Name="DynamicSetFilter"
            my:Caption="Dynamic Set Criteria">
  <my:Properties>
    <my:Property my:Name="AllEligibleResourcesFilterOption" my:Value="true"/>
    <my:Property my:Name="ShowSuggestions" my:Value="true"/>
    <my:Property my:Name="ExpandByDefault" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Filter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Filter}"/>
  </my:Properties>
</my:Control>
```

### Search Scope Definition

```xml
<my:Control my:TypeName="UocFilterBuilder" 
            my:Name="SearchScope"
            my:Caption="Search Scope Filter">
  <my:Properties>
    <my:Property my:Name="PermittedObjectTypes" my:Value="All"/>
    <my:Property my:Name="ShowPreview" my:Value="true"/>
    <my:Property my:Name="DefaultValue" my:Value="/Person[EmployeeStatus='Active']"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=SearchScope}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=SearchScope}"/>
  </my:Properties>
</my:Control>
```

## Common Filter Patterns

### Active Employees Filter

```xml
<!-- Filter for active employees in specific departments -->
<my:Control my:TypeName="UocFilterBuilder" my:Name="ActiveEmployees">
  <my:Properties>
    <my:Property my:Name="DefaultValue" 
                 my:Value="/Person[EmployeeStatus='Active' and (Department='IT' or Department='HR')]"/>
    <my:Property my:Name="PermittedObjectTypes" my:Value="Person"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Filter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Filter}"/>
  </my:Properties>
</my:Control>
```

### Manager Hierarchy Filter

```xml
<!-- Filter for all reports under a manager -->
<my:Control my:TypeName="UocFilterBuilder" my:Name="ManagerHierarchy">
  <my:Properties>
    <my:Property my:Name="PermittedObjectTypes" my:Value="Person"/>
    <my:Property my:Name="PermittedAttributeTypes" 
                 my:Value="Manager,Department,JobTitle,EmployeeType"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Filter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Filter}"/>
  </my:Properties>
</my:Control>
```

### Temporal Filter

```xml
<!-- Filter for resources created in last 30 days -->
<my:Control my:TypeName="UocFilterBuilder" my:Name="RecentResources">
  <my:Properties>
    <my:Property my:Name="DefaultValue" 
                 my:Value="/Resource[CreatedTime > '%FromToday_-30%']"/>
    <my:Property my:Name="AllowCustomXPath" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Filter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Filter}"/>
  </my:Properties>
</my:Control>
```

### Compliance Filter

```xml
<!-- Filter for non-compliant accounts -->
<my:Control my:TypeName="UocFilterBuilder" my:Name="ComplianceFilter">
  <my:Properties>
    <my:Property my:Name="PermittedObjectTypes" my:Value="Person,User"/>
    <my:Property my:Name="DefaultValue" 
                 my:Value="/Person[(PasswordLastSet &lt; '%FromToday_-90%') or (LastLogin &lt; '%FromToday_-180%')]"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ComplianceFilter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ComplianceFilter}"/>
  </my:Properties>
</my:Control>
```

## Filter Expression Wrapping

When using filters in Sets or Groups, wrap them properly:

```xml
<!-- In Set or Group configuration -->
<my:Control my:TypeName="UocTextBox" my:Name="WrappedFilter">
  <my:Properties>
    <!-- Wrap filter for FIM Service -->
    <my:Property my:Name="Text" 
                 my:Value="%FILTER_{Binding Source=object, Path=Filter}_END%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ComputedFilter}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ComputedFilter}"/>
  </my:Properties>
</my:Control>
```

## XPath Filter Examples

Common XPath patterns for filter builder:

```xpath
# All active employees
/Person[EmployeeStatus='Active']

# Users in specific department
/Person[Department='IT' or Department='Engineering']

# Resources with manager
/Person[Manager != null]

# Groups with members
/Group[ExplicitMember != null]

# Resources created this year
/Resource[CreatedTime > '%FromToday_-365%']

# Complex nested conditions
/Person[(Department='IT' and JobTitle contains 'Engineer') or 
        (Department='HR' and IsManager=true)]

# Reference-based filtering
/Person[Manager=/Person[DisplayName='John Smith']/ObjectID]
```

## Troubleshooting

### Issue: Filter Not Saving

**Cause**: Invalid XPath syntax or unsupported operators.

**Solution**: Use the visual builder or validate XPath:
```xml
<my:Property my:Name="AllowCustomXPath" my:Value="false"/>
```

### Issue: Attributes Not Available

**Cause**: PermittedAttributeTypes restriction.

**Solution**: Add required attributes to permitted list:
```xml
<my:Property my:Name="PermittedAttributeTypes" 
             my:Value="DisplayName,Department,Manager,EmployeeType"/>
```

### Issue: "All Eligible Resources" Not Working

**Cause**: AllEligibleResourcesFilterOption not enabled.

**Solution**: Enable the option:
```xml
<my:Property my:Name="AllEligibleResourcesFilterOption" my:Value="true"/>
```

### Issue: Filter Too Complex

**Cause**: Exceeds MaxDepth limit.

**Solution**: Increase max depth or simplify:
```xml
<my:Property my:Name="MaxDepth" my:Value="10"/>
```

## Performance Tips

1. **Use Indexed Attributes** in filter conditions
2. **Limit OR Conditions** - they're expensive
3. **Avoid Contains Operator** on large datasets
4. **Use Specific Object Types** to narrow scope
5. **Test Filters** before applying to production
6. **Cache Complex Filters** in hidden fields

## Accessibility

- Full keyboard navigation
- Screen reader compatible
- Keyboard shortcuts:
  - `Tab`: Navigate between conditions
  - `Space`: Toggle condition groups
  - `Enter`: Add new condition
  - `Delete`: Remove condition
  - `Ctrl+G`: Group selected conditions
- ARIA labels for all controls

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality)

## Best Practices

1. **Start Simple**: Build filters incrementally
2. **Use Templates**: Save common filters for reuse
3. **Document Filters**: Add descriptions for complex logic
4. **Test Thoroughly**: Verify filter results before production
5. **Consider Performance**: Avoid expensive operations
6. **Version Control**: Track filter changes

## Related Controls

- [UocTextBox](UocTextBox) - For manual XPath entry
- [UocListView](UocListView) - To preview filter results
- [UocDropDownList](UocDropDownList) - For predefined filter selection
- [Advanced Patterns](Advanced-Patterns) - Complex filtering scenarios

## Next Steps

- [Expressions](Expressions) - Understanding expression syntax
- [XML Schema Reference](XML-Schema-Reference) - Complete XPath reference
- [Control Properties Matrix](Control-Properties-Matrix) - All properties
- [Migration Guide](Migration-From-MIM-Portal) - Migrating RCDC filters