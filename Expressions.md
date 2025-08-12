# Expressions

Expressions enable dynamic behavior in Identity Director forms through conditional logic, calculations, and data transformations. They are evaluated in real-time as form data changes.

## Expression Syntax

All expressions must be wrapped with the expression markers:
```
%EXP_[expression content]_END%
```

## Expression Types

### 1. Comparison Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `==` | Equals | `{Binding Source=object, Path=Status} == 'Active'` |
| `!=` | Not equals | `{Binding Source=object, Path=Manager} != null` |
| `<` | Less than | `{Binding Source=object, Path=Age} < 65` |
| `>` | Greater than | `{Binding Source=object, Path=Salary} > 50000` |
| `<=` | Less than or equal | `{Binding Source=object, Path=YearsOfService} <= 5` |
| `>=` | Greater than or equal | `{Binding Source=object, Path=VacationDays} >= 10` |

### 2. Logical Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `AND` | Logical AND | `{Binding Source=object, Path=Status} == 'Active' AND {Binding Source=object, Path=Department} == 'IT'` |
| `OR` | Logical OR | `{Binding Source=object, Path=EmployeeType} == 'Contractor' OR {Binding Source=object, Path=EmployeeType} == 'Temp'` |
| `!` | Logical NOT | `!{Binding Source=object, Path=IsManager}` |

## Core Expression Patterns

### Concatenation Expression

Used to combine string values. The `MUSTAPPLY_` prefix ensures the entire expression returns null if any component is null - useful for building valid filters.

```xml
<!-- Simple concatenation -->
%EXP_{Binding Source=object, Path=FirstName} + ' ' + {Binding Source=object, Path=LastName}_END%

<!-- With null safety - returns null if any part is null -->
%EXP_MUSTAPPLY_{Binding Source=object, Path=Department} + '/' + {Binding Source=object, Path=Team}_END%

<!-- Building dynamic filters -->
<my:Property my:Name="Filter" 
             my:Value="%EXP_'/Person[Department=&quot;' + {Binding Source=object, Path=Department} + '&quot;]'_END%"/>
```

### Equivalence Check Expression

Compares values and returns boolean results. For multi-value string attributes, only the first value is compared.

```xml
<!-- Single condition -->
%EXP_{Binding Source=object, Path=Status} == 'Active'_END%

<!-- Multiple conditions with AND -->
%EXP_{Binding Source=object, Path=Status} == 'Active' AND {Binding Source=object, Path=Department} == 'IT'_END%

<!-- Multiple conditions with OR -->
%EXP_{Binding Source=object, Path=EmployeeType} == 'FullTime' OR {Binding Source=object, Path=EmployeeType} == 'PartTime'_END%

<!-- Not equal comparison -->
%EXP_{Binding Source=object, Path=Manager} != null_END%

<!-- Boolean value comparison -->
%EXP_{Binding Source=object, Path=IsActive} == 'true' AND {Binding Source=object, Path=IsManager} == 'false'_END%
```

### Negation Expression

Inverts boolean values, commonly used for visibility toggles.

```xml
<!-- Simple negation -->
%EXP_!{Binding Source=object, Path=IsExternal}_END%

<!-- Negate complex expression -->
%EXP_!({Binding Source=object, Path=Status} == 'Active' AND {Binding Source=object, Path=Department} == 'IT')_END%
```

### Filter Expression

Wraps values with XML filter prefix/postfix for Set and Group filters.

```xml
<!-- Convert attribute to filter format -->
%FILTER_{Binding Source=object, Path=DepartmentFilter}_END%

<!-- Use in ListFilter property -->
<my:Property my:Name="ListFilter" 
             my:Value="%FILTER_{Binding Source=object, Path=CustomFilter}_END%"/>
```

## Complex Expression Examples

### Dynamic Visibility Based on Multiple Criteria

```xml
<!-- Show control for active employees in specific departments -->
<my:Control my:TypeName="UocTextBox"
            my:Caption="Security Clearance"
            my:Visible="%EXP_{Binding Source=object, Path=Status} == 'Active' AND 
                        ({Binding Source=object, Path=Department} == 'Security' OR 
                         {Binding Source=object, Path=Department} == 'IT')_END%">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=SecurityClearance}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=SecurityClearance}"/>
  </my:Properties>
</my:Control>
```

### Conditional Default Values

```xml
<!-- Set default based on employee type -->
<my:Property my:Name="DefaultValue" 
             my:Value="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor' ? '90' : '365'_END%"/>

<!-- Generate email from name -->
<my:Property my:Name="DefaultValue" 
             my:Value="%EXP_{Binding Source=object, Path=FirstName} + '.' + 
                      {Binding Source=object, Path=LastName} + '@contoso.com'_END%"/>
```

### Cascading Field Dependencies

```xml
<!-- Enable field based on another field's value -->
<my:Control my:TypeName="UocDateTimeControl"
            my:Caption="Contract End Date"
            my:Enabled="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor'_END%">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
  </my:Properties>
</my:Control>

<!-- Show field only when parent field has value -->
<my:Control my:TypeName="UocTextBox"
            my:Caption="Building"
            my:Visible="%EXP_{Binding Source=object, Path=Office} != null AND {Binding Source=object, Path=Office} != ''_END%">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Building}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Building}"/>
  </my:Properties>
</my:Control>
```

### Permission-Based Visibility

```xml
<!-- Show sensitive data only to HR or managers -->
<my:Control my:TypeName="UocTextBox"
            my:Caption="Salary"
            my:Visible="%EXP_{Binding Source=user, Path=Department} == 'HR' OR 
                        {Binding Source=object, Path=Manager} == '%LoginID%'_END%">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Salary}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Salary}"/>
  </my:Properties>
</my:Control>
```

## Using Environment Variables in Expressions

Environment variables can be embedded within expressions:

```xml
<!-- Check if user is the owner -->
%EXP_{Binding Source=object, Path=Owner} == '%LoginID%'_END%

<!-- Check if date is in future -->
%EXP_{Binding Source=object, Path=ExpirationDate} > '%Today%'_END%

<!-- Use attribute value as variable -->
%EXP_{Binding Source=object, Path=Manager} == '%Attribute_CurrentApprover%'_END%

<!-- Calculate days from today -->
%EXP_{Binding Source=object, Path=ReviewDate} < '%FromToday_30%'_END%
```

## Expression Context

Expressions have access to various binding sources:

| Source | Description | Common Uses |
|--------|-------------|-------------|
| `object` | Current resource | Field values, comparisons |
| `schema` | Schema definitions | Metadata checks |
| `rights` | Permissions | Access control |
| `user` | Current user | User context checks |
| `localization` | Localized values | Multi-language support |

### Context Examples

```xml
<!-- Check current user's department -->
%EXP_{Binding Source=user, Path=Department} == 'IT'_END%

<!-- Check if user has modify rights -->
%EXP_{Binding Source=rights, Path=Salary} == 'Modify'_END%

<!-- Check schema property -->
%EXP_{Binding Source=schema, Path=AccountName.Required} == 'true'_END%
```

## Null and Empty Handling

Always check for null values to prevent expression errors:

```xml
<!-- Check for null -->
%EXP_{Binding Source=object, Path=Manager} != null_END%

<!-- Check for empty string -->
%EXP_{Binding Source=object, Path=Description} != ''_END%

<!-- Check for null OR empty -->
%EXP_{Binding Source=object, Path=Notes} != null AND {Binding Source=object, Path=Notes} != ''_END%

<!-- Safe concatenation with null check -->
%EXP_{Binding Source=object, Path=FirstName} != null ? 
     {Binding Source=object, Path=FirstName} + ' ' + {Binding Source=object, Path=LastName} : 
     {Binding Source=object, Path=LastName}_END%
```

## Multi-Value Attribute Handling

When working with multi-value attributes:

```xml
<!-- Check if multi-value contains any value -->
%EXP_{Binding Source=object, Path=ProxyAddresses} != null_END%

<!-- First value comparison (only first value is checked) -->
%EXP_{Binding Source=object, Path=ProxyAddresses} == 'smtp:user@contoso.com'_END%

<!-- Check count (requires custom function) -->
%EXP_{Binding Source=object, Path=MemberOf.Count} > 0_END%
```

## Performance Best Practices

### DO:
✅ Keep expressions simple and readable
✅ Check for null values before operations
✅ Use MUSTAPPLY_ for filter building
✅ Cache complex calculations in properties
✅ Test with various data states

### DON'T:
❌ Nest expressions more than 3 levels deep
❌ Perform heavy calculations in visibility expressions
❌ Forget null checks
❌ Use expressions when simple bindings suffice
❌ Mix AND/OR without parentheses

### Optimization Examples

```xml
<!-- GOOD: Simple, direct comparison -->
<my:Control my:Visible="%EXP_{Binding Source=object, Path=Status} == 'Active'_END%"/>

<!-- AVOID: Complex nested logic -->
<my:Control my:Visible="%EXP_({Binding Source=object, Path=Status} == 'Active' AND 
                        {Binding Source=object, Path=Department} == 'IT') AND 
                        ({Binding Source=object, Path=Level} > 3 OR 
                         {Binding Source=user, Path=IsAdmin} == 'true')_END%"/>

<!-- BETTER: Break into multiple conditions -->
<my:Grouping my:Visible="%EXP_{Binding Source=object, Path=Status} == 'Active'_END%">
  <my:Control my:Visible="%EXP_{Binding Source=object, Path=Department} == 'IT'_END%">
    <!-- Nested control with simpler expression -->
  </my:Control>
</my:Grouping>
```

## Common Use Cases

### Employee Type Specific Fields

```xml
<!-- Show contractor-specific fields -->
<my:Grouping my:Name="ContractorInfo" 
             my:Caption="Contractor Information"
             my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor'_END%">
  <!-- Contractor-specific controls -->
</my:Grouping>

<!-- Show intern-specific fields -->
<my:Grouping my:Name="InternInfo" 
             my:Caption="Internship Details"
             my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} == 'Intern'_END%">
  <!-- Intern-specific controls -->
</my:Grouping>
```

### Approval Workflows

```xml
<!-- Show approval section for pending requests -->
<my:Control my:TypeName="UocRadioButtonList"
            my:Caption="Approval Decision"
            my:Visible="%EXP_{Binding Source=object, Path=ApprovalStatus} == 'Pending' AND 
                        {Binding Source=object, Path=Approver} == '%LoginID%'_END%">
  <my:Options>
    <my:Option my:Caption="Approve" my:Value="Approved"/>
    <my:Option my:Caption="Reject" my:Value="Rejected"/>
  </my:Options>
</my:Control>
```

### Data Validation

```xml
<!-- Validate email domain -->
<my:Control my:TypeName="UocTextBox"
            my:Caption="Email"
            my:Enabled="%EXP_{Binding Source=object, Path=EmailDomain} == 'contoso.com'_END%">
  <my:Properties>
    <my:Property my:Name="ValidationExpression" 
                 my:Value="%EXP_%VALUE%.endsWith('@contoso.com')_END%"/>
    <my:Property my:Name="ValidationErrorMessage" 
                 my:Value="Email must be in contoso.com domain"/>
  </my:Properties>
</my:Control>
```

## Debugging Expressions

### Common Issues and Solutions

| Issue | Symptom | Solution |
|-------|---------|----------|
| Syntax Error | Control doesn't appear | Check brackets and quotes |
| Null Reference | Expression always false | Add null checks |
| Type Mismatch | Unexpected results | Verify data types match |
| Quote Escaping | XML parse error | Use `&quot;` for quotes |
| Complex Logic | Poor performance | Simplify or split expression |

### Testing Strategy

1. **Test with null values**: Ensure expressions handle missing data
2. **Test with empty strings**: Different from null in comparisons
3. **Test boolean values**: Use 'true'/'false' strings
4. **Test with special characters**: Escape XML entities
5. **Test permission scenarios**: Different user contexts

### Debug Tips

```xml
<!-- Add temporary label to show expression result -->
<my:Control my:TypeName="UocLabel" my:Caption="Debug: Expression Result">
  <my:Properties>
    <my:Property my:Name="Text" 
                 my:Value="%EXP_{Binding Source=object, Path=Status} == 'Active'_END%"/>
  </my:Properties>
</my:Control>

<!-- Use browser console to check binding values -->
<!-- Enable verbose logging in Identity Director settings -->
```

## Next Steps

- [Environment Variables](Environment-Variables) - System variables reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding data bindings
- [Dialog Configuration Language](Dialog-Configuration-Language) - Complete XML reference
- [Advanced Patterns](Advanced-Patterns) - Complex implementation patterns