# Advanced Patterns

This document provides advanced implementation patterns for complex real-world scenarios in Identity Director. These patterns demonstrate sophisticated techniques for building enterprise-grade identity management solutions.

## Complex Form Patterns

### Multi-Step Wizard with Progressive Disclosure

Create sophisticated onboarding wizards that reveal fields based on previous selections.

```xml
<?xml version="1.0" encoding="utf-8"?>
<my:ObjectControlConfiguration xmlns:my="http://schemas.microsoft.com/2006/09/ResourceManagement">
  <my:Panel>
    <!-- Step 1: Employee Type Selection -->
    <my:Grouping my:Name="Step1" my:Caption="Employee Information">
      <my:Control my:TypeName="UocRadioButtonList" 
                  my:Name="EmployeeType"
                  my:Caption="Employment Type">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeType}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeType}"/>
        </my:Properties>
        <my:Options>
          <my:Option my:Caption="Full Time Employee" my:Value="FTE"/>
          <my:Option my:Caption="Contractor" my:Value="Contractor"/>
          <my:Option my:Caption="Intern" my:Value="Intern"/>
          <my:Option my:Caption="Vendor" my:Value="Vendor"/>
        </my:Options>
      </my:Control>
      
      <!-- Common fields for all -->
      <my:Control my:TypeName="UocTextBox" 
                  my:Name="FirstName"
                  my:Caption="First Name">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=FirstName}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=FirstName}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
    
    <!-- Step 2: Employee-Specific Information -->
    <my:Grouping my:Name="Step2FTE" 
                 my:Caption="Employee Details"
                 my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} == 'FTE'_END%">
      <my:Control my:TypeName="UocDropDownList" 
                  my:Name="Department"
                  my:Caption="Department">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="ItemSource" 
                       my:Value="{Binding Source=schema, Path=Department.LocalizedAllowedValues}"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Department}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Department}"/>
        </my:Properties>
      </my:Control>
      
      <my:Control my:TypeName="UocIdentityPicker" 
                  my:Name="Manager"
                  my:Caption="Manager">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Mode" my:Value="SingleResult"/>
          <my:Property my:Name="Filter" 
                       my:Value="/Person[EmployeeType='FTE' and IsManager=true]"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Manager}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Manager}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
    
    <!-- Step 2: Contractor-Specific Information -->
    <my:Grouping my:Name="Step2Contractor" 
                 my:Caption="Contractor Details"
                 my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor'_END%">
      <my:Control my:TypeName="UocTextBox" 
                  my:Name="VendorCompany"
                  my:Caption="Vendor Company">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=VendorCompany}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=VendorCompany}"/>
        </my:Properties>
      </my:Control>
      
      <my:Control my:TypeName="UocDateTimeControl" 
                  my:Name="ContractEnd"
                  my:Caption="Contract End Date">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="DateTimeFormat" my:Value="Date"/>
          <my:Property my:Name="MinValue" my:Value="%Today%"/>
          <my:Property my:Name="MaxValue" my:Value="%FromToday_365%"/>
          <my:Property my:Name="DefaultValue" my:Value="%FromToday_90%"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
        </my:Properties>
      </my:Control>
      
      <my:Control my:TypeName="UocIdentityPicker" 
                  my:Name="Sponsor"
                  my:Caption="Internal Sponsor">
        <my:Properties>
          <my:Property my:Name="Required" my:Value="true"/>
          <my:Property my:Name="Mode" my:Value="SingleResult"/>
          <my:Property my:Name="Filter" 
                       my:Value="/Person[EmployeeType='FTE']"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Sponsor}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Sponsor}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
    
    <!-- Step 3: Access Requirements (Dynamic based on previous selections) -->
    <my:Grouping my:Name="Step3" 
                 my:Caption="Access Requirements"
                 my:Visible="%EXP_{Binding Source=object, Path=FirstName} != null AND 
                            {Binding Source=object, Path=LastName} != null_END%">
      <!-- Dynamic system access based on department -->
      <my:Control my:TypeName="UocCheckBox" 
                  my:Name="NeedsEmail"
                  my:Caption="Email Account"
                  my:Enabled="%EXP_{Binding Source=object, Path=EmployeeType} != 'Vendor'_END%">
        <my:Properties>
          <my:Property my:Name="DefaultValue" 
                       my:Value="%EXP_{Binding Source=object, Path=EmployeeType} == 'FTE' ? 
                                'true' : 'false'_END%"/>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=NeedsEmail}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=NeedsEmail}"/>
        </my:Properties>
      </my:Control>
      
      <!-- Conditional VPN access -->
      <my:Control my:TypeName="UocCheckBox" 
                  my:Name="NeedsVPN"
                  my:Caption="VPN Access"
                  my:Visible="%EXP_{Binding Source=object, Path=WorkLocation} == 'Remote' OR 
                             {Binding Source=object, Path=EmployeeType} == 'Contractor'_END%">
        <my:Properties>
          <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=NeedsVPN}"/>
          <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=NeedsVPN}"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

### Dynamic Form Generation Based on Metadata

Generate form fields dynamically based on resource type metadata.

```xml
<my:Grouping my:Name="DynamicAttributes" my:Caption="Additional Information">
  <!-- Dynamic fields based on object type -->
  <my:Control my:TypeName="UocListView" 
              my:Name="CustomAttributes"
              my:ExpandArea="true">
    <my:Properties>
      <!-- Filter to get custom attributes for this object type -->
      <my:Property my:Name="ListFilter" 
                   my:Value="%EXP_'/AttributeTypeDescription[ObjectType=' + 
                            {Binding Source=object, Path=ObjectType} + 
                            ' and IsCustom=true]'_END%"/>
      <my:Property my:Name="ColumnsToDisplay" 
                   my:Value="DisplayName;DataType;Required"/>
      <my:Property my:Name="ShowSearchControl" my:Value="false"/>
      <my:Property my:Name="EnableSelection" my:Value="false"/>
    </my:Properties>
  </my:Control>
  
  <!-- Generate input fields for each custom attribute -->
  <my:Control my:TypeName="UocCommonMultiValueControl"
              my:Name="CustomValues"
              my:Caption="Custom Attributes"
              my:Visible="%EXP_{Binding Source=object, Path=HasCustomAttributes} == true_END%">
    <my:Properties>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=CustomAttributeValues}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=CustomAttributeValues}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

## Advanced Validation Patterns

### Cross-Field Validation

Validate fields based on other field values.

```xml
<my:Grouping my:Name="DateValidation" my:Caption="Employment Dates">
  <!-- Start Date -->
  <my:Control my:TypeName="UocDateTimeControl" 
              my:Name="StartDate"
              my:Caption="Start Date">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="true"/>
      <my:Property my:Name="DateTimeFormat" my:Value="Date"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeStartDate}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeStartDate}"/>
    </my:Properties>
  </my:Control>
  
  <!-- End Date - Must be after Start Date -->
  <my:Control my:TypeName="UocDateTimeControl" 
              my:Name="EndDate"
              my:Caption="End Date"
              my:Enabled="%EXP_{Binding Source=object, Path=EmployeeStartDate} != null_END%">
    <my:Properties>
      <my:Property my:Name="DateTimeFormat" my:Value="Date"/>
      <!-- Dynamic minimum based on start date -->
      <my:Property my:Name="MinValue" 
                   my:Value="%EXP_{Binding Source=object, Path=EmployeeStartDate} != null ? 
                            {Binding Source=object, Path=EmployeeStartDate} : '%Today%'_END%"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeEndDate}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeEndDate}"/>
      <my:Property my:Name="ValidationErrorMessage" 
                   my:Value="End date must be after start date"/>
    </my:Properties>
  </my:Control>
  
  <!-- Review Date - Must be between Start and End -->
  <my:Control my:TypeName="UocDateTimeControl" 
              my:Name="ReviewDate"
              my:Caption="Performance Review Date"
              my:Visible="%EXP_{Binding Source=object, Path=EmployeeType} == 'FTE'_END%">
    <my:Properties>
      <my:Property my:Name="DateTimeFormat" my:Value="Date"/>
      <my:Property my:Name="MinValue" 
                   my:Value="{Binding Source=object, Path=EmployeeStartDate}"/>
      <my:Property my:Name="MaxValue" 
                   my:Value="%EXP_{Binding Source=object, Path=EmployeeEndDate} != null ? 
                            {Binding Source=object, Path=EmployeeEndDate} : '%FromToday_365%'_END%"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=NextReviewDate}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=NextReviewDate}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Async Validation with External Systems

Validate against external data sources.

```xml
<my:Control my:TypeName="UocTextBox" 
            my:Name="EmployeeID"
            my:Caption="Employee ID">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="RegularExpression" my:Value="^E[0-9]{6}$"/>
    <my:Property my:Name="RegularExpressionErrorMessage" 
                 my:Value="Format: E followed by 6 digits"/>
    <!-- Check uniqueness across systems -->
    <my:Property my:Name="UniquenessValidationXPath" 
                 my:Value="/Person[EmployeeID='%VALUE%' and ObjectID!='%ObjectID%']"/>
    <my:Property my:Name="UniquenessErrorMessage" 
                 my:Value="Employee ID already exists"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeID}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeID}"/>
  </my:Properties>
</my:Control>
```

## Performance Optimization Patterns

### Lazy Loading for Large Forms

Load form sections only when needed.

```xml
<my:Panel>
  <!-- Always loaded -->
  <my:Grouping my:Name="Essential" my:Caption="Essential Information">
    <!-- Critical fields here -->
  </my:Grouping>
  
  <!-- Lazy loaded tab -->
  <my:Grouping my:Name="History" 
               my:Caption="Employment History"
               my:Visible="%EXP_{Binding Source=user, Path=ViewDetailedHistory} == true_END%">
    <!-- Heavy list view that loads only when tab is selected -->
    <my:Control my:TypeName="UocListView" 
                my:Name="HistoryList">
      <my:Properties>
        <my:Property my:Name="ListFilter" 
                     my:Value="/Request[Target='%ObjectID%' and 
                              CreatedTime > '%FromToday_-365%']"/>
        <my:Property my:Name="PageSize" my:Value="20"/>
        <my:Property my:Name="ShowSearchControl" my:Value="true"/>
      </my:Properties>
    </my:Control>
  </my:Grouping>
</my:Panel>
```

### Optimized Multi-Value Editing

Efficient handling of large multi-value attributes.

```xml
<my:Control my:TypeName="UocCommonMultiValueControl"
            my:Name="GroupMemberships"
            my:Caption="Group Memberships"
            my:ExpandArea="true">
  <my:Properties>
    <!-- Virtual scrolling for large lists -->
    <my:Property my:Name="PageSize" my:Value="50"/>
    <!-- Debounced search -->
    <my:Property my:Name="SearchDebounce" my:Value="300"/>
    <!-- Batch operations -->
    <my:Property my:Name="EnableBulkOperations" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=MemberOf}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=MemberOf}"/>
  </my:Properties>
</my:Control>
```

## Security Patterns

### Role-Based Field Visibility

Show sensitive fields only to authorized users.

```xml
<my:Grouping my:Name="Compensation" 
             my:Caption="Compensation"
             my:Visible="%EXP_{Binding Source=user, Path=Department} == 'HR' OR 
                         {Binding Source=user, Path=IsManager} == true OR
                         {Binding Source=object, Path=Manager} == '%LoginID%'_END%">
  
  <!-- Salary - HR only -->
  <my:Control my:TypeName="UocNumericBox" 
              my:Name="Salary"
              my:Caption="Base Salary"
              my:Visible="%EXP_{Binding Source=user, Path=Department} == 'HR' OR
                         {Binding Source=rights, Path=Salary} != null_END%"
              my:RightsLevel="{Binding Source=rights, Path=Salary}">
    <my:Properties>
      <my:Property my:Name="MinValue" my:Value="0"/>
      <my:Property my:Name="MaxValue" my:Value="999999"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Salary}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Salary}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Bonus - HR and direct manager -->
  <my:Control my:TypeName="UocNumericBox" 
              my:Name="Bonus"
              my:Caption="Annual Bonus"
              my:Visible="%EXP_{Binding Source=user, Path=Department} == 'HR' OR
                         {Binding Source=object, Path=Manager} == '%LoginID%'_END%">
    <my:Properties>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Bonus}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Bonus}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Delegation Patterns

Allow temporary access delegation.

```xml
<my:Grouping my:Name="Delegation" 
             my:Caption="Access Delegation"
             my:Visible="%EXP_{Binding Source=object, Path=ObjectID} == '%LoginID%'_END%">
  
  <!-- Enable delegation -->
  <my:Control my:TypeName="UocCheckBox" 
              my:Name="EnableDelegation"
              my:Caption="Enable Temporary Delegation">
    <my:Properties>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=IsDelegationEnabled}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=IsDelegationEnabled}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Delegate selection -->
  <my:Control my:TypeName="UocIdentityPicker" 
              my:Name="DelegateTo"
              my:Caption="Delegate To"
              my:Visible="%EXP_{Binding Source=object, Path=IsDelegationEnabled} == true_END%">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="true"/>
      <my:Property my:Name="Mode" my:Value="SingleResult"/>
      <!-- Can only delegate to peers or reports -->
      <my:Property my:Name="Filter" 
                   my:Value="%EXP_'/Person[Manager=&quot;' + 
                            {Binding Source=object, Path=Manager} + '&quot; or Manager=&quot;' + 
                            '%LoginID%' + '&quot;]'_END%"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DelegatedTo}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=DelegatedTo}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Delegation period -->
  <my:Control my:TypeName="UocDateTimeControl" 
              my:Name="DelegationEnd"
              my:Caption="Delegation Ends"
              my:Visible="%EXP_{Binding Source=object, Path=IsDelegationEnabled} == true_END%">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="true"/>
      <my:Property my:Name="DateTimeFormat" my:Value="DateTime"/>
      <my:Property my:Name="MinValue" my:Value="%Today%"/>
      <my:Property my:Name="MaxValue" my:Value="%FromToday_30%"/>
      <my:Property my:Name="DefaultValue" my:Value="%FromToday_7%"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=DelegationEndTime}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=DelegationEndTime}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

## Integration Patterns

### External Data Source Integration

Pull data from external systems dynamically.

```xml
<my:Grouping my:Name="CostCenter" my:Caption="Cost Center Information">
  <!-- Department drives cost center -->
  <my:Control my:TypeName="UocDropDownList" 
              my:Name="Department"
              my:Caption="Department">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="true"/>
      <my:Property my:Name="ItemSource" 
                   my:Value="{Binding Source=schema, Path=Department.LocalizedAllowedValues}"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Department}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Department}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Cost center filtered by department -->
  <my:Control my:TypeName="UocDropDownList" 
              my:Name="CostCenter"
              my:Caption="Cost Center"
              my:Enabled="%EXP_{Binding Source=object, Path=Department} != null_END%">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="true"/>
      <!-- Dynamic filter based on department -->
      <my:Property my:Name="ItemSource" 
                   my:Value="%EXP_'/CostCenter[Department=&quot;' + 
                            {Binding Source=object, Path=Department} + '&quot;]'_END%"/>
      <my:Property my:Name="ValuePath" my:Value="CostCenterCode"/>
      <my:Property my:Name="CaptionPath" my:Value="DisplayName"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=CostCenter}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=CostCenter}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Auto-populate manager based on cost center -->
  <my:Control my:TypeName="UocIdentityPicker" 
              my:Name="CostCenterManager"
              my:Caption="Cost Center Manager"
              my:Enabled="false">
    <my:Properties>
      <!-- Automatically set based on cost center selection -->
      <my:Property my:Name="DefaultValue" 
                   my:Value="%EXP_{Binding Source=object, Path=CostCenter/Manager}_END%"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=CostCenterManager}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Workflow Integration Patterns

Trigger workflows based on form input.

```xml
<my:Grouping my:Name="AccessRequest" my:Caption="Access Request">
  <!-- Request type determines workflow -->
  <my:Control my:TypeName="UocRadioButtonList" 
              my:Name="RequestType"
              my:Caption="Request Type">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="true"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=RequestType}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=RequestType}"/>
    </my:Properties>
    <my:Options>
      <my:Option my:Caption="Standard Access" my:Value="Standard"/>
      <my:Option my:Caption="Privileged Access" my:Value="Privileged"/>
      <my:Option my:Caption="Emergency Access" my:Value="Emergency"/>
    </my:Options>
  </my:Control>
  
  <!-- Business justification - required for privileged -->
  <my:Control my:TypeName="UocTextBox" 
              my:Name="Justification"
              my:Caption="Business Justification"
              my:Visible="%EXP_{Binding Source=object, Path=RequestType} != 'Standard'_END%"
              my:ExpandArea="true">
    <my:Properties>
      <my:Property my:Name="Required" 
                   my:Value="%EXP_{Binding Source=object, Path=RequestType} != 'Standard'_END%"/>
      <my:Property my:Name="Rows" my:Value="4"/>
      <my:Property my:Name="MaxLength" my:Value="500"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Justification}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Justification}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Approval path preview -->
  <my:Control my:TypeName="UocLabel" 
              my:Name="ApprovalPath"
              my:Caption="Approval Required From">
    <my:Properties>
      <my:Property my:Name="Text" 
                   my:Value="%EXP_{Binding Source=object, Path=RequestType} == 'Standard' ? 
                            'Manager' : 
                            {Binding Source=object, Path=RequestType} == 'Privileged' ? 
                            'Manager → Security Team' : 
                            'Manager → Security Team → CISO'_END%"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

## Real-World Scenarios

### Employee Onboarding Wizard

Complete onboarding form with all patterns combined.

```xml
<?xml version="1.0" encoding="utf-8"?>
<my:ObjectControlConfiguration xmlns:my="http://schemas.microsoft.com/2006/09/ResourceManagement">
  <my:Panel>
    <!-- Header with progress indicator -->
    <my:Grouping my:Name="Header" my:IsHeader="true">
      <my:Control my:TypeName="UocCaptionControl" my:Name="Title">
        <my:Properties>
          <my:Property my:Name="Source" 
                       my:Value="%EXP_'New Employee Onboarding - ' + 
                                {Binding Source=object, Path=DisplayName}_END%"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
    
    <!-- Step 1: Personal Information -->
    <my:Grouping my:Name="PersonalInfo" my:Caption="1. Personal Information">
      <!-- Implementation from patterns above -->
    </my:Grouping>
    
    <!-- Step 2: Employment Details -->
    <my:Grouping my:Name="Employment" 
                 my:Caption="2. Employment Details"
                 my:Enabled="%EXP_{Binding Source=object, Path=FirstName} != null AND 
                            {Binding Source=object, Path=LastName} != null_END%">
      <!-- Implementation from patterns above -->
    </my:Grouping>
    
    <!-- Step 3: System Access -->
    <my:Grouping my:Name="SystemAccess" 
                 my:Caption="3. System Access"
                 my:Enabled="%EXP_{Binding Source=object, Path=Department} != null AND 
                            {Binding Source=object, Path=Manager} != null_END%">
      <!-- Implementation from patterns above -->
    </my:Grouping>
    
    <!-- Step 4: Equipment -->
    <my:Grouping my:Name="Equipment" 
                 my:Caption="4. Equipment"
                 my:Enabled="%EXP_{Binding Source=object, Path=WorkLocation} != null_END%">
      <!-- Implementation from patterns above -->
    </my:Grouping>
    
    <!-- Step 5: Review & Submit -->
    <my:Grouping my:Name="Review" 
                 my:Caption="5. Review & Submit"
                 my:Enabled="%EXP_{Binding Source=object, Path=NeedsEmail} != null_END%">
      <my:Control my:TypeName="UocRequestSummary" 
                  my:Name="Summary"
                  my:ExpandArea="true">
        <my:Properties>
          <my:Property my:Name="ShowAllChanges" my:Value="true"/>
        </my:Properties>
      </my:Control>
    </my:Grouping>
  </my:Panel>
</my:ObjectControlConfiguration>
```

### Access Request with Approval Preview

Show users what approvals will be required.

```xml
<my:Grouping my:Name="ApprovalPreview" my:Caption="Approval Requirements">
  <!-- Resource selection -->
  <my:Control my:TypeName="UocIdentityPicker" 
              my:Name="RequestedResource"
              my:Caption="Requested Resource"
              my:Mode="MultipleResult">
    <my:Properties>
      <my:Property my:Name="UsageKeywords" my:Value="Group;Application;Role"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=RequestedResources}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=RequestedResources}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Dynamic approval requirements -->
  <my:Control my:TypeName="UocListView" 
              my:Name="ApprovalChain"
              my:Caption="Required Approvals"
              my:ExpandArea="true"
              my:Visible="%EXP_{Binding Source=object, Path=RequestedResources} != null_END%">
    <my:Properties>
      <!-- Show approval chain based on resource sensitivity -->
      <my:Property my:Name="ListFilter" 
                   my:Value="%EXP_'/ApprovalConfig[ResourceID in ' + 
                            {Binding Source=object, Path=RequestedResources} + ']'_END%"/>
      <my:Property my:Name="ColumnsToDisplay" 
                   my:Value="ApproverRole;ApproverName;SLA;EscalationPath"/>
      <my:Property my:Name="ShowTitleBar" my:Value="false"/>
    </my:Properties>
  </my:Control>
  
  <!-- Estimated approval time -->
  <my:Control my:TypeName="UocLabel" 
              my:Name="EstimatedTime"
              my:Caption="Estimated Approval Time">
    <my:Properties>
      <my:Property my:Name="Text" 
                   my:Value="%EXP_{Binding Source=object, Path=RequestedResources.Count} > 5 ? 
                            '3-5 business days' : '1-2 business days'_END%"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

## Anti-Patterns to Avoid

### ❌ Overly Complex Expressions

```xml
<!-- BAD: Too complex, hard to maintain -->
<my:Control my:Visible="%EXP_(({Binding Source=object, Path=Status} == 'Active' AND 
                        {Binding Source=object, Path=Department} == 'IT') OR 
                        ({Binding Source=object, Path=Status} == 'Pending' AND 
                        {Binding Source=user, Path=IsAdmin} == true)) AND 
                        ({Binding Source=object, Path=Manager} != null OR 
                        {Binding Source=object, Path=Sponsor} != null) AND 
                        {Binding Source=object, Path=ExpirationDate} > '%Today%'_END%">
```

### ✅ Better: Break into Multiple Conditions

```xml
<!-- GOOD: Use groupings to simplify logic -->
<my:Grouping my:Visible="%EXP_{Binding Source=object, Path=ExpirationDate} > '%Today%'_END%">
  <my:Grouping my:Visible="%EXP_{Binding Source=object, Path=Status} == 'Active' OR 
                           {Binding Source=object, Path=Status} == 'Pending'_END%">
    <my:Control my:Visible="%EXP_{Binding Source=object, Path=Department} == 'IT' OR 
                            {Binding Source=user, Path=IsAdmin} == true_END%">
      <!-- Control here -->
    </my:Control>
  </my:Grouping>
</my:Grouping>
```

### ❌ Circular Dependencies

```xml
<!-- BAD: Field A depends on B, B depends on A -->
<my:Control my:Name="FieldA" 
            my:Enabled="%EXP_{Binding Source=object, Path=FieldB} != null_END%">
  <!-- ... -->
</my:Control>
<my:Control my:Name="FieldB" 
            my:Enabled="%EXP_{Binding Source=object, Path=FieldA} != null_END%">
  <!-- ... -->
</my:Control>
```

### ✅ Better: Clear Dependency Chain

```xml
<!-- GOOD: Clear hierarchy -->
<my:Control my:Name="PrimaryField">
  <!-- ... -->
</my:Control>
<my:Control my:Name="DependentField" 
            my:Enabled="%EXP_{Binding Source=object, Path=PrimaryField} != null_END%">
  <!-- ... -->
</my:Control>
```

## Performance Best Practices

1. **Minimize Complex Expressions** in frequently evaluated properties
2. **Use Pagination** for ListViews with large datasets
3. **Lazy Load** tabs and sections not immediately visible
4. **Cache Repeated Calculations** in hidden controls
5. **Debounce Validations** that make server calls
6. **Virtual Scrolling** for long lists
7. **Batch Updates** for multi-value controls

## Testing Strategies

### Test Cases for Advanced Patterns

```xml
<!-- Test data generator -->
<my:Grouping my:Name="TestData" 
             my:Caption="Test Data Generator"
             my:Visible="%EXP_{Binding Source=user, Path=IsTestMode} == true_END%">
  <my:Control my:TypeName="UocActionBar" my:Name="TestActions">
    <my:Properties>
      <my:Property my:Name="Actions" my:Value="GenerateTestData;ValidateForm;ExportConfig"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

## Next Steps

- [XML Schema Reference](XML-Schema-Reference) - Complete element reference
- [Control Properties Matrix](Control-Properties-Matrix) - All property details
- [Frontend Architecture](Frontend-Architecture) - Technical implementation
- [Dialog Configuration Language](Dialog-Configuration-Language) - Language overview
- [Migration Guide](Migration-From-MIM-Portal) - Upgrading existing forms