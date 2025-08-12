# UocIdentityPicker

The Identity Picker control enables users to search, browse, and select resource references in the system. It provides an intelligent search interface with auto-complete functionality and an optional browse dialog for discovering resources.

## Overview

The UocIdentityPicker consists of:
- **Resolve Box**: Text input with auto-complete for quick resource selection
- **Browse Button**: Opens a dialog for searching and selecting resources
- **Multi-Select Support**: Can handle both single and multiple resource selections
- **Smart Resolution**: Resolves partial names and searches across multiple attributes

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocIdentityPicker" |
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
| **Source** | Binding | Yes* | - | Data source for the selected value(s) |
| **Target** | Binding | Yes* | - | Data target for saving the selected value(s) |
| **Value** | Binding | No** | - | Combined source/target (legacy) |
| **Mode** | String | No | SingleResult | Selection mode: "SingleResult" or "MultipleResult" |
| **Required** | Boolean | No | false | Makes selection mandatory |
| **ReadOnly** | Boolean | No | false | Disables editing |

*Use either Source/Target OR Value (legacy)
**Deprecated - use Source/Target instead

### Search Configuration

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **UsageKeywords** | String | No | - | Resource type filters (comma-separated, e.g., "Person,Group") |
| **Filter** | String/Expression | No | - | XPath filter to limit available resources |
| **ResultObjectType** | String | No | Resource | Expected object type(s) |
| **AttributesToSearch** | String | No | DisplayName | Attributes to search (semicolon-separated) |
| **AutocompleteFilter** | String | No | - | Additional filter for autocomplete results |

### Display Configuration

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ColumnsToDisplay** | String | No | DisplayName | Columns in browse dialog (semicolon-separated) |
| **Rows** | Integer | No | 1 | Display rows for multi-select mode |
| **ListViewTitle** | String | No | - | Title for the browse dialog |
| **PreviewTitle** | String | No | - | Title for the preview pane |
| **MainSearchScreenText** | String | No | - | Instructions in browse dialog |
| **ShowButton** | Boolean | No | true | Show/hide browse button |
| **PreviewObjectCount** | Integer | No | 5 | Number of items to preview |

### Validation Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **AllowedSelection** | String | No | - | XPath defining valid selections |
| **AllowedSelectionErrorMessage** | String | No | - | Error message for invalid selections |

## Usage Examples

### Basic Single Selection

```xml
<my:Control my:TypeName="UocIdentityPicker" 
            my:Name="Manager"
            my:Caption="{Binding Source=schema, Path=Manager.DisplayName}"
            my:Description="{Binding Source=schema, Path=Manager.Description}"
            my:RightsLevel="{Binding Source=rights, Path=Manager}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Mode" my:Value="SingleResult"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Manager}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Manager}"/>
  </my:Properties>
</my:Control>
```

### Filtered Selection with Type Restriction

```xml
<my:Control my:TypeName="UocIdentityPicker" 
            my:Name="Approver"
            my:Caption="Select Approver">
  <my:Properties>
    <my:Property my:Name="Mode" my:Value="SingleResult"/>
    <my:Property my:Name="UsageKeywords" my:Value="Person"/>
    <my:Property my:Name="Filter" my:Value="/Person[IsApprover=true]"/>
    <my:Property my:Name="AttributesToSearch" my:Value="DisplayName;AccountName;Email"/>
    <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName;Department;JobTitle"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Approver}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Approver}"/>
  </my:Properties>
</my:Control>
```

### Multi-Selection with Groups and Users

```xml
<my:Control my:TypeName="UocIdentityPicker" 
            my:Name="Members"
            my:Caption="Group Members"
            my:RightsLevel="{Binding Source=rights, Path=ExplicitMember}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Mode" my:Value="MultipleResult"/>
    <my:Property my:Name="Rows" my:Value="10"/>
    <my:Property my:Name="UsageKeywords" my:Value="Person,Group"/>
    <my:Property my:Name="AttributesToSearch" my:Value="DisplayName;AccountName;Email"/>
    <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName;ObjectType;Email"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ExplicitMember}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ExplicitMember}"/>
    <my:Property my:Name="ListViewTitle" my:Value="Select Group Members"/>
    <my:Property my:Name="PreviewTitle" my:Value="Selected Members"/>
  </my:Properties>
</my:Control>
```

### Dynamic Filter Based on Other Fields

```xml
<my:Control my:TypeName="UocIdentityPicker" 
            my:Name="DepartmentManager"
            my:Caption="Department Manager"
            my:Enabled="%EXP_{Binding Source=object, Path=Department} != null_END%">
  <my:Properties>
    <my:Property my:Name="Mode" my:Value="SingleResult"/>
    <!-- Dynamic filter based on selected department -->
    <my:Property my:Name="Filter" 
                 my:Value="%EXP_'/Person[Department=&quot;' + 
                          {Binding Source=object, Path=Department} + 
                          '&quot; and IsManager=true]'_END%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DepartmentManager}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=DepartmentManager}"/>
  </my:Properties>
</my:Control>
```

### Validation with Allowed Selection

```xml
<my:Control my:TypeName="UocIdentityPicker" 
            my:Name="EmergencyContact"
            my:Caption="Emergency Contact">
  <my:Properties>
    <my:Property my:Name="Mode" my:Value="SingleResult"/>
    <my:Property my:Name="UsageKeywords" my:Value="Person"/>
    <!-- Only allow selection of active employees -->
    <my:Property my:Name="AllowedSelection" 
                 my:Value="/Person[EmployeeStatus='Active']"/>
    <my:Property my:Name="AllowedSelectionErrorMessage" 
                 my:Value="Please select an active employee as emergency contact"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmergencyContact}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmergencyContact}"/>
  </my:Properties>
</my:Control>
```

### Advanced Multi-Select with Custom Display

```xml
<my:Control my:TypeName="UocIdentityPicker" 
            my:Name="ProjectTeam"
            my:Caption="Project Team Members"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="Mode" my:Value="MultipleResult"/>
    <my:Property my:Name="Rows" my:Value="15"/>
    <my:Property my:Name="UsageKeywords" my:Value="Person,Group,ServiceAccount"/>
    <my:Property my:Name="AttributesToSearch" 
                 my:Value="DisplayName;AccountName;Email;EmployeeID"/>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="DisplayName;JobTitle;Department;Manager/DisplayName;Email"/>
    <my:Property my:Name="Filter" 
                 my:Value="/Resource[ObjectType='Person' or ObjectType='Group' or ObjectType='ServiceAccount']"/>
    <my:Property my:Name="ShowButton" my:Value="true"/>
    <my:Property my:Name="PreviewObjectCount" my:Value="10"/>
    <my:Property my:Name="MainSearchScreenText" 
                 my:Value="Search for team members by name, email, or employee ID"/>
    <my:Property my:Name="ListViewTitle" my:Value="Add Project Team Members"/>
    <my:Property my:Name="PreviewTitle" my:Value="Current Team:"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ProjectTeam}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ProjectTeam}"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Manager Selection with Hierarchy

```xml
<!-- Only show managers at same or higher level -->
<my:Control my:TypeName="UocIdentityPicker" my:Name="Manager">
  <my:Properties>
    <my:Property my:Name="Filter" 
                 my:Value="/Person[JobLevel >= %Attribute_JobLevel% and IsManager=true]"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Manager}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Manager}"/>
  </my:Properties>
</my:Control>
```

### Delegate Selection

```xml
<!-- Allow selection of peers or direct reports -->
<my:Control my:TypeName="UocIdentityPicker" my:Name="Delegate">
  <my:Properties>
    <my:Property my:Name="Filter" 
                 my:Value="/Person[Manager='%LoginID%' or Manager='%Attribute_Manager%']"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Delegate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Delegate}"/>
  </my:Properties>
</my:Control>
```

### Owner Assignment

```xml
<!-- Default to current user, allow selection from department -->
<my:Control my:TypeName="UocIdentityPicker" my:Name="Owner">
  <my:Properties>
    <my:Property my:Name="DefaultValue" my:Value="%LoginID%"/>
    <my:Property my:Name="Filter" 
                 my:Value="/Person[Department='%Attribute_Department%']"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Owner}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Owner}"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: "No Display Name" Appears

**Cause**: Current user lacks permissions to read the referenced object.

**Solution**: Ensure user has Read permissions on these attributes of referenced objects:
- ObjectType
- ObjectID  
- DisplayName

### Issue: Browse Button Not Working

**Cause**: No UsageKeywords or Filter specified.

**Solution**: Add either UsageKeywords or Filter property:
```xml
<my:Property my:Name="UsageKeywords" my:Value="Person"/>
<!-- OR -->
<my:Property my:Name="Filter" my:Value="/Person"/>
```

### Issue: Can't Select Multiple Items

**Cause**: Mode not set to MultipleResult or attribute is single-valued.

**Solution**: 
1. Set Mode to MultipleResult
2. Ensure the bound attribute is multi-valued
```xml
<my:Property my:Name="Mode" my:Value="MultipleResult"/>
```

### Issue: Search Not Finding Users

**Cause**: AttributesToSearch not configured properly.

**Solution**: Add commonly searched attributes:
```xml
<my:Property my:Name="AttributesToSearch" 
             my:Value="DisplayName;AccountName;Email;EmployeeID"/>
```

## Performance Tips

1. **Use Specific Filters**: Narrow results with XPath filters
2. **Limit Columns**: Only display necessary columns
3. **Set UsageKeywords**: Improves search performance
4. **Use ResultObjectType**: Helps optimize queries
5. **Implement Pagination**: For large result sets, use with UocListView instead

## Accessibility

- Supports keyboard navigation (Tab, Enter, Escape)
- Screen reader compatible
- ARIA labels for browse button and search field
- Keyboard shortcuts:
  - `Tab`: Navigate between elements
  - `Enter`: Open browse dialog or select item
  - `Delete`: Remove selected item (multi-select)
  - `Escape`: Close browse dialog

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support  
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality only)

## Related Controls

- [UocListView](UocListView) - For displaying lists of resources
- [UocDropDownList](UocDropDownList) - For predefined selections
- [UocRadioButtonList](UocRadioButtonList) - For small sets of choices

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Advanced Patterns](Advanced-Patterns) - Complex implementation examples
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding bindings