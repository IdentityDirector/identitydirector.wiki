# Quick Start Guide

This guide will help you create your first custom form in Identity Director in under 15 minutes. We'll build a simple employee form with common controls and basic validation.

## Prerequisites

- Identity Director installed and running
- Access to MIM Portal or Identity Director admin interface
- Basic understanding of XML

## Step 1: Create a ViewConfiguration Object

1. Navigate to **Administration** → **All Resources**
2. Click **New** → **ObjectVisualizationConfiguration**
3. Fill in:
   - **Display Name**: "Employee Edit Form"
   - **Target Object Type**: Person
   - **Applies To Edit**: ✓ (checked)

## Step 2: Basic Form Structure

In the **Configuration Data** field, paste this starter template:

```xml
<?xml version="1.0" encoding="utf-8"?>
<my:ObjectControlConfiguration xmlns:my="http://schemas.microsoft.com/2006/09/ResourceManagement">
  <my:Panel>
    <my:Grouping my:Name="Header" my:IsHeader="true">
      <my:Control my:TypeName="UocCaptionControl" my:Name="Caption">
        <my:Properties>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DisplayName}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
    
    <my:Grouping my:Name="BasicInfo" my:Caption="Basic Information">
      <!-- We'll add controls here -->
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

## Step 3: Add Common Controls

Now let's add typical employee fields. Replace `<!-- We'll add controls here -->` with:

### Text Input (Name Fields)

```xml
<!-- First Name -->
<my:Control my:TypeName="UocTextBox" 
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

<!-- Last Name -->
<my:Control my:TypeName="UocTextBox" 
            my:Caption="{Binding Source=schema, Path=LastName.DisplayName}"
            my:RightsLevel="{Binding Source=rights, Path=LastName}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=LastName}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=LastName}"/>
  </my:Properties>
</my:Control>
```

### Email with Validation

```xml
<!-- Email Address -->
<my:Control my:TypeName="UocTextBox" 
            my:Caption="Email Address"
            my:RightsLevel="{Binding Source=rights, Path=Email}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="RegularExpression" 
                 my:Value="^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Please enter a valid email address"/>
    <my:Property my:Name="UniquenessValidationXPath" 
                 my:Value="/Person[Email='%VALUE%']"/>
    <my:Property my:Name="UniquenessErrorMessage" 
                 my:Value="This email address is already registered"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Email}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Email}"/>
  </my:Properties>
</my:Control>
```

### Date Picker (Start Date)

```xml
<!-- Start Date -->
<my:Control my:TypeName="UocDateTimeControl" 
            my:Caption="Start Date"
            my:RightsLevel="{Binding Source=rights, Path=EmployeeStartDate}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="DateTimeFormat" my:Value="DateTime"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeStartDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeStartDate}"/>
  </my:Properties>
</my:Control>
```

### Dropdown List (Department)

```xml
<!-- Department -->
<my:Control my:TypeName="UocDropDownList" 
            my:Caption="Department"
            my:RightsLevel="{Binding Source=rights, Path=Department}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Department}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Department}"/>
  </my:Properties>
  <my:Options>
    <my:Option my:Caption="Sales" my:Value="Sales"/>
    <my:Option my:Caption="Marketing" my:Value="Marketing"/>
    <my:Option my:Caption="Engineering" my:Value="Engineering"/>
    <my:Option my:Caption="Human Resources" my:Value="HR"/>
    <my:Option my:Caption="Finance" my:Value="Finance"/>
  </my:Options>
</my:Control>
```

### Checkbox (Active Status)

```xml
<!-- Active Employee -->
<my:Control my:TypeName="UocCheckBox" 
            my:Caption="Active Employee"
            my:RightsLevel="{Binding Source=rights, Path=IsActive}">
  <my:Properties>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=IsActive}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=IsActive}"/>
  </my:Properties>
</my:Control>
```

### Identity Picker (Manager)

```xml
<!-- Manager -->
<my:Control my:TypeName="UocIdentityPicker" 
            my:Caption="Manager"
            my:RightsLevel="{Binding Source=rights, Path=Manager}">
  <my:Properties>
    <my:Property my:Name="Mode" my:Value="SingleResult"/>
    <my:Property my:Name="UsageKeywords" my:Value="Person"/>
    <my:Property my:Name="AttributesToSearch" my:Value="DisplayName;AccountName;Email"/>
    <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName;Department;Email"/>
    <my:Property my:Name="ListViewTitle" my:Value="Select Manager"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Manager}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Manager}"/>
  </my:Properties>
</my:Control>
```

## Step 4: Add a Second Tab

Add another grouping after the BasicInfo grouping:

```xml
<my:Grouping my:Name="ContactInfo" my:Caption="Contact Information">
  <!-- Phone Number -->
  <my:Control my:TypeName="UocTextBox" 
              my:Caption="Phone Number"
              my:RightsLevel="{Binding Source=rights, Path=OfficePhone}">
    <my:Properties>
      <my:Property my:Name="RegularExpression" 
                   my:Value="^\+?[1-9]\d{1,14}$"/>
      <my:Property my:Name="RegularExpressionErrorMessage" 
                   my:Value="Please enter a valid phone number"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=OfficePhone}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=OfficePhone}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Office Location -->
  <my:Control my:TypeName="UocTextBox" 
              my:Caption="Office Location"
              my:RightsLevel="{Binding Source=rights, Path=Office}">
    <my:Properties>
      <my:Property my:Name="MaxLength" my:Value="100"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Office}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Office}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Address (Multi-line) -->
  <my:Control my:TypeName="UocTextBox" 
              my:Caption="Address"
              my:ExpandArea="true"
              my:RightsLevel="{Binding Source=rights, Path=Address}">
    <my:Properties>
      <my:Property my:Name="Rows" my:Value="3"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Address}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Address}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

## Step 5: Add Conditional Logic

Let's show a contract end date only for contractors:

```xml
<my:Grouping my:Name="EmploymentDetails" my:Caption="Employment Details">
  <!-- Employee Type -->
  <my:Control my:TypeName="UocRadioButtonList" 
              my:Caption="Employee Type"
              my:RightsLevel="{Binding Source=rights, Path=EmployeeType}">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="true"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeType}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeType}"/>
    </my:Properties>
    <my:Options>
      <my:Option my:Caption="Full Time" my:Value="FullTime"/>
      <my:Option my:Caption="Part Time" my:Value="PartTime"/>
      <my:Option my:Caption="Contractor" my:Value="Contractor"/>
    </my:Options>
  </my:Control>
  
  <!-- Contract End Date - Only visible for contractors -->
  <my:Control my:TypeName="UocDateTimeControl" 
              my:Caption="Contract End Date"
              my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} = 'Contractor'_END%"
              my:RightsLevel="{Binding Source=rights, Path=ContractEndDate}">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="true"/>
      <my:Property my:Name="DateTimeFormat" my:Value="Date"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

## Step 6: Save and Test

1. Click **Submit** to save your ViewConfiguration
2. Navigate to a Person resource
3. Click **Edit** - you should see your new form!

## Complete Example

Here's the complete configuration:

```xml
<?xml version="1.0" encoding="utf-8"?>
<my:ObjectControlConfiguration xmlns:my="http://schemas.microsoft.com/2006/09/ResourceManagement">
  <my:Panel>
    <!-- Header -->
    <my:Grouping my:Name="Header" my:IsHeader="true">
      <my:Control my:TypeName="UocCaptionControl" my:Name="Caption">
        <my:Properties>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DisplayName}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
    
    <!-- Basic Information Tab -->
    <my:Grouping my:Name="BasicInfo" my:Caption="Basic Information">
      <!-- First Name -->
      <my:Control my:TypeName="UocTextBox" 
                  my:Caption="{Binding Source=schema, Path=FirstName.DisplayName}"
                  my:RightsLevel="{Binding Source=rights, Path=FirstName}">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=FirstName}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=FirstName}"/>
        </my:Properties>
      </my:Control>
      
      <!-- Last Name -->
      <my:Control my:TypeName="UocTextBox" 
                  my:Caption="{Binding Source=schema, Path=LastName.DisplayName}"
                  my:RightsLevel="{Binding Source=rights, Path=LastName}">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=LastName}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=LastName}"/>
        </my:Properties>
      </my:Control>
      
      <!-- Email -->
      <my:Control my:TypeName="UocTextBox" 
                  my:Caption="Email Address"
                  my:RightsLevel="{Binding Source=rights, Path=Email}">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="RegularExpression" 
                       my:Value="^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"/>
          <my:Property my:Name="RegularExpressionErrorMessage" 
                       my:Value="Please enter a valid email address"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Email}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Email}"/>
        </my:Properties>
      </my:Control>
      
      <!-- Department -->
      <my:Control my:TypeName="UocDropDownList" 
                  my:Caption="Department"
                  my:RightsLevel="{Binding Source=rights, Path=Department}">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Department}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Department}"/>
        </my:Properties>
        <my:Options>
          <my:Option my:Caption="Sales" my:Value="Sales"/>
          <my:Option my:Caption="Marketing" my:Value="Marketing"/>
          <my:Option my:Caption="Engineering" my:Value="Engineering"/>
          <my:Option my:Caption="Human Resources" my:Value="HR"/>
          <my:Option my:Caption="Finance" my:Value="Finance"/>
        </my:Options>
      </my:Control>
      
      <!-- Manager -->
      <my:Control my:TypeName="UocIdentityPicker" 
                  my:Caption="Manager"
                  my:RightsLevel="{Binding Source=rights, Path=Manager}">
        <my:Properties>
          <my:Property my:Name="Mode" my:Value="SingleResult"/>
          <my:Property my:Name="UsageKeywords" my:Value="Person"/>
          <my:Property my:Name="AttributesToSearch" my:Value="DisplayName;AccountName"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Manager}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Manager}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
    
    <!-- Contact Information Tab -->
    <my:Grouping my:Name="ContactInfo" my:Caption="Contact Information">
      <my:Control my:TypeName="UocTextBox" 
                  my:Caption="Phone Number"
                  my:RightsLevel="{Binding Source=rights, Path=OfficePhone}">
        <my:Properties>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=OfficePhone}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=OfficePhone}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

## Tips for Success

### DO:
- ✅ Always use schema bindings for captions
- ✅ Set RightsLevel on every control
- ✅ Test with a non-admin account
- ✅ Use Required property for mandatory fields
- ✅ Provide helpful error messages

### DON'T:
- ❌ Hardcode captions (use schema bindings)
- ❌ Forget RightsLevel (breaks permissions)
- ❌ Use complex expressions unnecessarily
- ❌ Create too many tabs (3-5 is optimal)

## Next Steps

Now that you have a working form:

1. **Add More Controls**: See [Controls Reference](Controls)
2. **Learn Advanced Bindings**: Read [Data Sources and Bindings](Data-Sources---Bindings)
3. **Master Expressions**: Study [Expressions](Expressions)
4. **Create Wizards**: Check [View Types](View-Types)
5. **Optimize Performance**: Review [Advanced Configurations](Advanced-Configurations)

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Form doesn't appear | Check "Applies To Edit" is checked |
| Controls are read-only | Verify RightsLevel and user permissions |
| Validation not working | Check RegularExpression syntax |
| Binding errors | Verify attribute names match schema |
| Tab is empty | Check control Visible conditions |

## Getting Help

- Check the [Dialog Configuration Language](Dialog-Configuration-Language) reference
- Review control-specific documentation
- Test in a development environment first
- Use browser DevTools to inspect errors