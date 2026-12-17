# UocListView

The ListView control displays tabular data from resource queries with support for pagination, sorting, filtering, and inline actions. It provides a powerful interface for viewing and managing collections of resources.

## Overview

The UocListView offers:
- **Dynamic Queries**: Filter resources using XPath expressions
- **Pagination**: Handle large datasets efficiently
- **Custom Columns**: Display any resource attributes
- **Action Bar**: Integrate custom actions and tools
- **Selection Modes**: Single or multi-select capabilities
- **Inline Editing**: Modify resources directly in the list
- **Export Options**: Export data to various formats

> **Important**: UocListView controls do not work in Create Dialog Configurations because searching objects via XPath Filter requires the underlying object to exist in the database.

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocListView" |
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
| **ListFilter** | String/Expression | Yes* | - | XPath filter for resource query |
| **SelectedValue** | Binding | No** | - | Binding for multi-value reference attributes |
| **ResultObjectType** | String | No | Resource | Expected object type for results |
| **ColumnsToDisplay** | String | Yes | - | Semicolon-separated list of attributes to display |
| **PageSize** | Integer | No | 100 | Number of items per page |
| **EnableSelection** | Boolean | No | true | Enable row selection. Checkboxes only appear if the list has an action that works on selected rows |
| **SingleSelection** | Boolean | No | false | Limit to single selection |
| **ReadOnly** | Boolean | No | false | Disable all editing |

*Required unless using SelectedValue for multi-value attributes
**Used for multi-value reference attribute binding

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ShowTitleBar** | Boolean | No | false | Show the control's caption as title above the list. Not used if ListViewTitle is set |
| **ListViewTitle** | String | No | - | Custom title text |
| **MainSearchScreenText** | String | No | - | Search instructions text |
| **EmptyResultText** | String | No | - | Message when no results |
| **ShowRefreshButton** | Boolean | No | false | Display refresh button |
| **ShowPaginator** | Boolean/Expression | No | true | Show/hide the list footer: rows per page, page navigation, total items and load time. See [Hiding the Paginator](#hiding-the-paginator) |
| **ShowSearchControl** | Boolean | No | false | Show search box (deprecated) |
| **ShowPreview** | Boolean | No | false | Show preview pane (deprecated) |
| **ShowActionBar** | Boolean | No | Auto | Show action bar (auto-enabled with actions) |

### Hiding the Paginator

Set **ShowPaginator** to `false` to hide the footer below the list. Without the property, the footer is always shown.

> **Important**: Hiding the paginator does not load more rows. Only the first **PageSize** rows are shown (100 if PageSize is not set). Users cannot reach any further rows, and nothing tells them that there are more. Set PageSize higher than the number of rows you expect, or use the property on purpose for a "top N" list.

- The "manage" dialog of the list is not affected and always shows its paginators.
- The value can be a binding or an expression. Only a value of `false` hides the footer.
- ShowPaginator is an Identity Director property. It does not exist in the MIM Portal.
- Available from Identity Director version 2026.51.16.

### Action Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ActionBarResources** | String | No | - | Comma-separated list of action keywords, ActionBarResources with matching usage keywords will be displayed |
| **ActionBarKeywords** | String | No | - | Comma-separated list of keywords, Searchscopes with this keywords will be used by the filter option, if the defaultFilter Action Bar Item is configured. |
| **ListViewAddTitle** | String | No | - | Title for manage dialog (left part - add section) |
| **UsageKeywords** | String | No | - | Comma-separated list of keywords, Searchscopes with this keywords can be used to show available objects in the manage dialog. This takes priority over the Filter option. |
| **Filter** | String | No | - | Filter for available objects in the manage dialog. Only used if UsageKeywords is not set. |

## Usage Examples

### Basic Resource List

```xml
<my:Control my:TypeName="UocListView" 
            my:Name="UserList"
            my:Caption="Active Users"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="ListFilter" my:Value="/Person[EmployeeStatus='Active']"/>
    <my:Property my:Name="ResultObjectType" my:Value="Person"/>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="DisplayName;Department;JobTitle;Manager/DisplayName;Email"/>
    <my:Property my:Name="PageSize" my:Value="20"/>
    <my:Property my:Name="EmptyResultText" my:Value="No active users found"/>
    <my:Property my:Name="ShowRefreshButton" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Short List without Paginator

```xml
<my:Control my:TypeName="UocListView" 
            my:Name="DirectReportsShort"
            my:Caption="Direct Reports"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="ListFilter" my:Value="/Person[Manager='%ObjectID%']"/>
    <my:Property my:Name="ResultObjectType" my:Value="Person"/>
    <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName,JobTitle,Department"/>
    <!-- higher than the number of rows you expect -->
    <my:Property my:Name="PageSize" my:Value="50"/>
    <my:Property my:Name="ShowPaginator" my:Value="false"/>
  </my:Properties>
</my:Control>
```

### Request Management List with Actions

```xml
<my:Control my:TypeName="UocListView" 
            my:Name="RequestList"
            my:Caption="Pending Requests"
            my:Description="Requests awaiting approval"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="ListFilter" 
                 my:Value="/Request[RequestStatus='Pending' and Target='%ObjectID%']"/>
    <my:Property my:Name="ResultObjectType" my:Value="Request"/>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="DisplayName;RequestType;Requestor/DisplayName;CreatedTime;RequestStatus"/>
    <my:Property my:Name="PageSize" my:Value="15"/>
    <my:Property my:Name="EnableSelection" my:Value="true"/>
    <my:Property my:Name="SingleSelection" my:Value="false"/>
    <my:Property my:Name="ActionBarResources" my:Value="ApproveAction,RejectAction,DeferAction"/>
    <my:Property my:Name="ShowTitleBar" my:Value="true"/>
    <my:Property my:Name="ListViewTitle" my:Value="Pending Approval Requests"/>
  </my:Properties>
</my:Control>
```

### Multi-Value Reference Attribute Binding

```xml
<my:Control my:TypeName="UocListView" 
            my:Name="GroupMemberships"
            my:Caption="Group Memberships"
            my:Description="Groups this user belongs to"
            my:RightsLevel="{Binding Source=rights, Path=MemberOf}">
  <my:Properties>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="DisplayName;Description;Owner/DisplayName;MembershipType"/>
    <my:Property my:Name="UsageKeywords" my:Value="GroupMembership"/>
    <my:Property my:Name="SelectedValue" my:Value="{Binding Source=object, Path=MemberOf}"/>
    <my:Property my:Name="PageSize" my:Value="25"/>
    <my:Property my:Name="EnableSelection" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Filtered List with Dynamic Criteria

```xml
<my:Control my:TypeName="UocListView" 
            my:Name="DirectReports"
            my:Caption="Direct Reports"
            my:Visible="%EXP_{Binding Source=object, Path=IsManager} == true_END%">
  <my:Properties>
    <my:Property my:Name="ListFilter" 
                 my:Value="/Person[Manager='%ObjectID%' and EmployeeStatus!='Terminated']"/>
    <my:Property my:Name="ResultObjectType" my:Value="Person"/>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="DisplayName;JobTitle;Department;HireDate;NextReviewDate"/>
    <my:Property my:Name="PageSize" my:Value="50"/>
    <my:Property my:Name="ShowRefreshButton" my:Value="true"/>
    <my:Property my:Name="EmptyResultText" my:Value="No direct reports"/>
  </my:Properties>
</my:Control>
```

### Membership Request History

```xml
<my:Control my:TypeName="UocListView" 
            my:Name="RequestHistory"
            my:Caption="Access Request History"
            my:Description="Recent membership requests"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="ListFilter" 
                 my:Value="/MembershipRequest[MembershipRequestUser='%ObjectID%' and 
                          CreatedTime > '%FromToday_-90%']"/>
    <my:Property my:Name="ResultObjectType" my:Value="MembershipRequest"/>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="MembershipRequestRole;MembershipRequestType;MembershipRequestStatus;
                          MembershipRequestValidFrom;MembershipRequestValidTo;ApprovedBy/DisplayName"/>
    <my:Property my:Name="PageSize" my:Value="10"/>
    <my:Property my:Name="ShowTitleBar" my:Value="false"/>
    <my:Property my:Name="EnableSelection" my:Value="false"/>
    <my:Property my:Name="ReadOnly" my:Value="true"/>
  </my:Properties>
</my:Control>
```

### Resource Search with Selection

```xml
<my:Control my:TypeName="UocListView" 
            my:Name="ResourceSelector"
            my:Caption="Select Resources"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="ListFilter" 
                 my:Value="%EXP_'/Resource[DisplayName contains &quot;' + 
                          {Binding Source=user, Path=SearchText} + '&quot;]'_END%"/>
    <my:Property my:Name="ResultObjectType" my:Value="Resource"/>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="DisplayName;ObjectType;Description;CreatedTime"/>
    <my:Property my:Name="PageSize" my:Value="20"/>
    <my:Property my:Name="EnableSelection" my:Value="true"/>
    <my:Property my:Name="SingleSelection" my:Value="false"/>
    <my:Property my:Name="ShowRefreshButton" my:Value="true"/>
    <my:Property my:Name="MainSearchScreenText" 
                 my:Value="Select resources to include in the operation"/>
  </my:Properties>
</my:Control>
```

### Audit Log View

```xml
<my:Control my:TypeName="UocListView" 
            my:Name="AuditLog"
            my:Caption="Audit Trail"
            my:Description="Recent changes to this resource"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="ListFilter" 
                 my:Value="/Request[Target='%ObjectID%' and 
                          RequestStatus='Completed' and 
                          CompletedTime > '%FromToday_-30%']"/>
    <my:Property my:Name="ResultObjectType" my:Value="Request"/>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="DisplayName;Creator/DisplayName;CreatedTime;
                          Operation;RequestStatus;CompletedTime"/>
    <my:Property my:Name="PageSize" my:Value="25"/>
    <my:Property my:Name="ReadOnly" my:Value="true"/>
    <my:Property my:Name="EmptyResultText" my:Value="No audit entries in the last 30 days"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Manager Dashboard

```xml
<!-- Combined view for managers -->
<my:Grouping my:Name="ManagerDashboard" my:Caption="Team Overview">
  <!-- Active team members -->
  <my:Control my:TypeName="UocListView" my:Name="ActiveTeam">
    <my:Properties>
      <my:Property my:Name="ListFilter" 
                   my:Value="/Person[Manager='%ObjectID%' and EmployeeStatus='Active']"/>
      <my:Property my:Name="ColumnsToDisplay" 
                   my:Value="DisplayName;JobTitle;WorkLocation;LastLogin"/>
      <my:Property my:Name="PageSize" my:Value="15"/>
    </my:Properties>
  </my:Control>
  
  <!-- Pending approvals -->
  <my:Control my:TypeName="UocListView" my:Name="PendingApprovals">
    <my:Properties>
      <my:Property my:Name="ListFilter" 
                   my:Value="/ApprovalRequest[Approver='%ObjectID%' and Status='Pending']"/>
      <my:Property my:Name="ColumnsToDisplay" 
                   my:Value="RequestType;Requestor/DisplayName;CreatedTime;Priority"/>
      <my:Property my:Name="ActionBarResources" my:Value="ApproveAction,RejectAction"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Related Resources Pattern

```xml
<!-- Show related resources based on attributes -->
<my:Control my:TypeName="UocListView" 
            my:Name="RelatedUsers"
            my:Caption="Users in Same Department">
  <my:Properties>
    <my:Property my:Name="ListFilter" 
                 my:Value="%EXP_'/Person[Department=&quot;' + 
                          {Binding Source=object, Path=Department} + 
                          '&quot; and ObjectID!=&quot;%ObjectID%&quot;]'_END%"/>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="DisplayName;JobTitle;Email;Manager/DisplayName"/>
    <my:Property my:Name="PageSize" my:Value="20"/>
  </my:Properties>
</my:Control>
```

### Hierarchical View

```xml
<!-- Show organizational hierarchy -->
<my:Control my:TypeName="UocListView" 
            my:Name="OrgHierarchy"
            my:Caption="Organizational Structure">
  <my:Properties>
    <!-- Show peers (same manager) -->
    <my:Property my:Name="ListFilter" 
                 my:Value="%EXP_'/Person[Manager=&quot;' + 
                          {Binding Source=object, Path=Manager} + 
                          '&quot; and ObjectID!=&quot;%ObjectID%&quot;]'_END%"/>
    <my:Property my:Name="ColumnsToDisplay" 
                 my:Value="DisplayName;JobTitle;Department;Email"/>
    <my:Property my:Name="ListViewTitle" my:Value="Team Members"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: No Results Displayed

**Cause**: Filter syntax error or permissions issue.

**Solution**: 
- Verify XPath filter syntax
- Check user has read permissions on queried attributes
- Test filter in FIM Service directly
```xml
<!-- Ensure proper quote escaping -->
<my:Property my:Name="ListFilter" 
             my:Value="/Person[Department='IT' and Status='Active']"/>
```

### Issue: Columns Show "No Display Name"

**Cause**: User lacks permissions to read the attribute.

**Solution**: Ensure proper rights configuration:
```xml
<my:Control my:RightsLevel="{Binding Source=rights, Path=AttributeName}">
```

### Issue: ListView Not Working in Create Form

**Cause**: XPath queries require existing database objects.

**Solution**: Use ListView only in Edit/View configurations, not Create:
- Use UocDropDownList or UocIdentityPicker for Create forms
- Consider conditional visibility to show ListView only after creation

### Issue: Performance Problems with Large Datasets

**Cause**: Inefficient filter or too many columns.

**Solution**:
```xml
<!-- Optimize with indexed attributes and pagination -->
<my:Property my:Name="PageSize" my:Value="10"/>
<my:Property my:Name="ListFilter" 
             my:Value="/Person[EmployeeStatus='Active' and Department='IT']"/>
```

### Issue: Rows Are Missing and There Is No Paginator

**Cause**: ShowPaginator is `false` and the list has more rows than PageSize.

**Solution**: Increase PageSize, or remove ShowPaginator so that users can page through the list:
```xml
<my:Property my:Name="PageSize" my:Value="200"/>
<my:Property my:Name="ShowPaginator" my:Value="false"/>
```

### Issue: Actions Not Appearing

**Cause**: ActionBarResources not properly configured.

**Solution**: Verify action configurations exist:
```xml
<my:Property my:Name="ActionBarResources" my:Value="Action1,Action2"/>
<my:Property my:Name="EnableSelection" my:Value="true"/>
```

## Performance Tips

1. **Use Indexed Attributes** in filters for faster queries
2. **Limit Columns** to essential attributes only
3. **Set Appropriate PageSize** (10-25 for optimal performance)
4. **Avoid Complex Joins** in ColumnsToDisplay
5. **Use ResultObjectType** to optimize query execution
6. **Cache Static Lists** using hidden controls
7. **Implement Lazy Loading** with conditional visibility

## Accessibility

- Keyboard navigation with arrow keys
- Screen reader support for table data
- Keyboard shortcuts:
  - `Tab`: Navigate between elements
  - `↑/↓`: Navigate rows
  - `Space`: Select row
  - `Enter`: Activate default action
  - `Ctrl+A`: Select all (multi-select mode)
  - `Page Up/Down`: Navigate pages

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality, no advanced features)

## Deprecated Properties

These properties are maintained for backward compatibility but should not be used:

| Property | Replacement |
|----------|-------------|
| ShowPreview | Not required in Identity Director |
| ShowSearchControl | Use defaultFilter in ActionBarResources |
| ItemClickBehavior | Not required in Identity Director |
| ShowActionBar | Auto-enabled when ActionBarResources is set |

## Related Controls

- [UocIdentityPicker](UocIdentityPicker) - For selecting individual resources
- [UocDropDownList](UocDropDownList) - For predefined lists
- [UocCommonMultiValueControl](UocCommonMultiValueControl) - For editing multi-value attributes
- [UocFilterBuilder](UocFilterBuilder) - For building dynamic queries

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding data bindings
- [Advanced Patterns](Advanced-Patterns) - Complex ListView scenarios