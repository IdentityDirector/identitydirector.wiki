# Dialog Configuration Language

### Expressions

<<<CANNOT CONVERT h2>>>Used to concat string values.
Can be used with a MUSTAPPLY_ switch, if one input is null whole expression returns null. This is useful when building filters for identity pickers or list views which would be invalid if one of the inputs is not present.

```
%EXP_{​​​​​​Binding}​​​​​​ + 'static string' + {​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​..._END%
%EXP_MUSTAPPLY_{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​+ 'static string' + {​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​..._END%
```

<<<CANNOT CONVERT h2>>>Used to check multiple attributes. Returns a boolean value.If comparing multivalue string attributes, only the first value is compared!
```
%EXP_{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​=='Value' AND {​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​=='Value' OR {​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​!='Value'_END%
```
Boolean Binding Example
```
%EXP_{​​​​​​​​​​​​​​​​​​​​​​​​​​​BooleanBinding}​​​​​​​​​​​​​​​​​​​​​​​​​​​=='true' AND {​​​​​​​​​​​​​​​​​​​​​​​​​​​BooleanBinding2}​​​​​​​​​​​​​​​​​​​​​​​​​​​=='false'_END%
```

<<<CANNOT CONVERT h2>>>Used to negate boolean values. (RCDC Visibility Toggles)
```
%EXP_!{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​_END%
```

<<<CANNOT CONVERT h2>>>Adds the filter xml pre- and postfix to the variable. This is used for Set and Groupfilters, which have a xml post- and prefix.
```
%FILTER_{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​_END%
```


### Environment Variables

Can be used in all expressions, properties, etc.

| Name<br /> |  |
| --- | --- |
| Object ID from current user | %LoginID% |
| Domain from current user | %LoginDomain% |
| Today's date | %Today% |
| Object ID from resource | %ObjectID% |
| x days from today | %FromToday_X% |
| Attribute of current resource | %Attribute_x% |





### Data Sources / Bindings

All Bindings are automatically two way bindings.
{​​Binding Source=x, Path=y}​​​​​​​​​


| Type | Source | Path |
| --- | --- | --- |
| Current Object | object | [AttributeName] |
| Schema | schema | [AttributeName].DisplayName<br />[AttributeName].Description<br />[AttributeName].StringRegex<br />[AttributeName].IntegerValueMinimum<br />[AttributeName].IntegerValueMaximum<br />[AttributeName].LocalizedAllowedValues<br /> |
| Rights | rights | [AttributeName] |
| Current User | user | [AttributeName] |
| Reference Attributes | object | [AttributeName/AttributeName] e.g. DisplayName of Manager (Read Only)<br /> |
| Locale Selection | schemaLocConfig | SupportedLanguageCode |
| Localized Values | localization | [AttributeName]<br /> |
| Sync Rule Data Source (MV Data Object) | syncruledatasource | [AttributeName] |




### Localization Config Examples

# DisplayName/Description Localization

```
<my:Grouping my:Name="Languages" my:Caption="%SYMBOL_LanguagesTabCaption_END%">
  <my:Control my:Name="Languagelist" my:TypeName="UocDropDownList" my:Caption="%SYMBOL_LanguageListCaption_END%" my:Description="%SYMBOL_LanguageListDescription_END%">
     <my:Properties>
       <my:Property my:Name="ValuePath" my:Value="Value"/>
       <my:Property my:Name="CaptionPath" my:Value="Caption"/>
       <my:Property my:Name="HintPath" my:Value="Hint"/>
       <my:Property my:Name="ItemSource" my:Value="{Binding Source=schemaLocConfig, Path=SupportedLanguageCode, Mode=TwoWay}"/>
       <my:Property my:Name="SelectedValue" my:Value="{Binding Source=schemaLocConfig, Path=SupportedLanguageCode, Mode=TwoWay}"/>
     </my:Properties>
   </my:Control>
   <my:Control my:Name="LocalizedDisplayName" my:TypeName="UocTextBox" my:Caption="%SYMBOL_LocalizedDisplayNameCaption_END%" my:Description="%SYMBOL_LocalizedDisplayNameDescription_END%">
     <my:Properties>
       <my:Property my:Name="Text" my:Value="{Binding Source=localization, Path=DisplayName, Mode=TwoWay}"/>
     </my:Properties>
   </my:Control>
   <my:Control my:Name="LocalizedDescription" my:TypeName="UocTextBox" my:Caption="%SYMBOL_LocalizedDescriptionCaption_END%" my:Description="%SYMBOL_LocalizedDescriptionDescription_END%">
     <my:Properties>
       <my:Property my:Name="Text" my:Value="{Binding Source=localization, Path=Description, Mode=TwoWay}"/>
     </my:Properties>
   </my:Control>
</my:Grouping>
```

# StringResources Localization

```
<my:Grouping my:Name="Languages" my:Caption="%SYMBOL_LanguagesTabCaption_END%">
  <my:Control my:Name="Languagelist" my:TypeName="UocDropDownList" my:Caption="%SYMBOL_LanguageListCaption_END%" my:Description="%SYMBOL_LanguageListDescription_END%">
    <my:Options>
      <my:Option my:Caption="%SYMBOL_LanguageNeutraleItemCaption_END%" my:Value="*" my:Hint="" />
    </my:Options>
    <my:Properties>
      <my:Property my:Name="ValuePath" my:Value="Value"/>
      <my:Property my:Name="CaptionPath" my:Value="Caption"/>
      <my:Property my:Name="HintPath" my:Value="Hint"/>
      <my:Property my:Name="ItemSource" my:Value="{Binding Source=schemaLocConfig, Path=SupportedLanguageCode, Mode=TwoWay}"/>
      <my:Property my:Name="SelectedValue" my:Value="{Binding Source=schemaLocConfig, Path=SupportedLanguageCode, Mode=TwoWay}"/>
    </my:Properties>
  </my:Control>
  <my:Control my:Name="StringResources" my:TypeName="UocFileUpload"  my:Caption="{Binding Source=schema, Path=StringResources.DisplayName}" my:Description="{Binding Source=schema, Path=StringResources.Description}" my:RightsLevel="{Binding Source=rights, Path=StringResources}">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="{Binding Source=schema, Path=stringresources.Required}"/>
      <my:Property my:Name="ContentType" my:Value="Text"/>
      <my:Property my:Name="AllowedFileTypes" my:Value="*.xml; *.txt; *.config"/>
      <my:Property my:Name="Value" my:Value="{Binding Source=localization, Path=StringResources, Mode=TwoWay}"/>
      <my:Property my:Name="PromptForNoValue" my:Value="%SYMBOL_PromptForStringResourcesNoValue_END%"/>
      <my:Property my:Name="PromptedFileName" my:Value="stringresources.xml"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Panel

The Panel is the core element in an layout. It supports unlimited groupings (tabs). Performance is decreasing when using more than 20 groupings. All attributes of the Panel are ignored. The following is the XSD schema for the Panel element:
```
<xsd:element name="Panel">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="my:Grouping" minOccurs="1" maxOccurs="*"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:element>
```


### Grouping

The Grouping element defines the overall layout of a panel. It acts as a container that groups together individual controls into different sections and tabs. The following is the XSD schema for the Grouping element:

```
<xsd:element name="Grouping">
     <xsd:complexType>
          <xsd:sequence>
               <xsd:element ref="my:Control" minOccurs="1" maxOccurs="*"/>
          </xsd:sequence>
          <xsd:attribute ref="my:Name"/>
          <xsd:attribute ref="my:Caption"/>
          <xsd:attribute ref="my:Description"/>
          <xsd:attribute ref="my:Enabled"/>
          <xsd:attribute ref="my:Visible"/>
          <xsd:attribute ref="my:IsHeader"/>
          <xsd:attribute ref="my:IsSummary"/>
     </xsd:complexType>
</xsd:element>
```
There are three types of Groupings:

1. __Header Grouping__: A Header Grouping is optional. There can only be one Header Grouping in a Panel. A Header Grouping appears on top of a panel as caption.  Only one UocCaptionControl is allowed to be used in this grouping. For an example of a Header Grouping see the Sample section.
1. __Content Groupings__: At least one Content Grouping is required. There can be multiple Content Groupings in a Panel. A Content Grouping appears as the main content of an Dialog Configuration page. Each Content Grouping appears as a tab in the same Panel and can hold an unlimited amount of controls. See the Sample section below for an example of a Content Grouping.
1. __Summary Grouping__: A Summary Grouping is optional. There can only be one Summary Grouping in a Panel. The Summary Grouping appears as a confirmation dialog, where all changes are listed after finishing the dialog.
<<<CANNOT CONVERT h2>>>
1. Caption: The Caption appears as the header caption in a Header Grouping. It appears as the tab caption of a content grouping.
1. Enabled: An optional Boolean attribute, Enabled is set to true when it is missing. If Enabled is set to false, the end user sees a Disabled tab. This attribute is functional only in a Content grouping.Not working in Wizard Mode.
1. Visible: You can hide an RCDC page tab by setting this attribute to false. By default, this optional, Boolean-type attribute is set to true. This attribute is functional only in a Content Grouping and in a Summary Grouping.
1. IsHeader: This attribute is an optional, Boolean attribute that defines whether the Grouping is a Header Grouping. If this attribute is not specified, it is set to false.
1. IsSummary: This is an optional, Boolean attribute that defines whether the Grouping is a Summary Grouping. If this attribute is not specified it is set to false.
1. Description: Not Used.
1. Name: Not used.
<<<CANNOT CONVERT h2>>>### Content Grouping

```
<my:Grouping my:Caption="Content Grouping">
    ...
</my:Grouping>
```
![](img-9-bd69cb84a0cc4fdd88d30ec2d7f6cfbf.png)



### Summary Grouping

```
<my:Grouping my:IsSummary="true">
</my:Grouping>
```

### Header Grouping

```
<my:Grouping my:IsHeader="true">
   <my:Control my:Description="{​​Binding Source=object, Path=DisplayName}​​​​​​​​​">
   </my:Control>
</my:Grouping>
```



### All Controls

__Default Attributes__

- my:ExpandArea
- my:Visible
- my:Caption
- my:Description
- my:Name
- my:RightsLevel

__Default Properties__

- ReadOnly (If true, the control is not editable)
- Required (If true, the value of this control must not be null)
- Source (Binding to an attribute where the value for the control is read)
- Target (Binding to an attribute where the value of the control is stored)
- DefaultValue (If the source value of the control is null, this default value is used)


### Control: UocActionBar

This control can be used to open attribute references or when navigating to other view types
__Properties__

- LinkedObject (Used as base resource for following view types: Object Site, Timeline Site, Tree Site, Wizard)
- ActionBarResources (All Action Bar Resources with this Usage Keywords are displayed, multiple keywords should be seperated with ',')
__Sample Section__
```
<my:Control my:Name="ActionBar" my:TypeName="UocActionBar" my:Caption="My Action Bar" my:Description="Displays all Action Bar Resources with UsageKeyword MyActionBar">
    <my:Properties>
        <my:Property my:Name="LinkedObject" my:Value="{Binding Source=object, Path=ObjectID}"/>
        <my:Property my:Name="ActionBarResources" my:Value="MyActionBar"/>
    </my:Properties>
</my:Control>
```



### Control: UocAttributeFlowControl

This control is used for synchronization rule configuration. Estimated release in Dec 18.

### Control: UocCaptionControl

This control is used to display a caption in the RCDC. It displays the value of my:Caption

__Properties__
There are no properties for this control.

__Sample Section__
```
<my:Control my:Name="SampleCaption" my:TypeName="UocCaptionControl" my:Caption="This is a sample caption.">
</my:Control>
```


### Control: UocCheckBox

__Properties__

- Checked (Checkbox specific, when specified it's replacing standard Source and Target properties)
- Text (Optional text attribute, text is shown on the right of the check box)
__Sample Section__
```
<my:Control my:Name="MailEnabled" my:TypeName="UocCheckBox" my:Caption="{​​​Binding Source=schema, Path=MailEnabled.DisplayName}​​​" my:Description="{​​​Binding Source=schema, Path=MailEnabled.Description}​​​" my:RightsLevel="{​​​Binding Source=rights, Path=MailEnabled}​​​">
    <my:Properties>
        <my:Property my:Name="Checked" my:Value="{​​​Binding Source=object, Path=MailEnabled}​​​"/>
        <my:Property my:Name="Text" my:Value="{​​​Binding Source=schema, Path=MailEnabled.DisplayName}​​​"/>
    </my:Properties>
</my:Control>
```



### Control: UocColorPicker

__Properties__

- Default properties
__Sample Section__
```
<my:Control my:Name="Color" my:TypeName="UocColorPicker" my:Caption="{​​​Binding Source=schema, Path=Color.DisplayName}​​​​​​​​​​" my:Description="{​​​​​​​​​​Binding Source=schema, Path=Color.Description}​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​Binding Source=rights, Path=Color}​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="{​​​​​​​​​​Binding Source=object, Path=Color}​​​​​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​Binding Source=object, Path=Color}​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```



### Control: UocIcon

__Properties__

- Default properties
__Sample Section__
```
<my:Control my:Name="Icon" my:TypeName="UocIcon" my:Caption="{​​​​​​​Binding Source=schema, Path=Icon.DisplayName}​​​​​​​" my:Description="{​​​​​​​​​​​​​​Binding Source=schema, Path=Icon.Description}​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​Binding Source=rights, Path=Icon}​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="{​​​​​​​​​​​​​​Binding Source=object, Path=Icon}​​​​​​​​​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​​​​​Binding Source=object, Path=Icon}​​​​​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```



### Control: UocCommonMultiValueControl


__Properties__

- DataType (This is a required, string-type attribute. You can specify this as a__String__,__Integer__, or__DateTime__type explicitly.A Multivalued Reference type should be handled by__UOCListView__or__UOCIdentityPicker__. Multivalued Boolean is not a supported data type.)
- PreviewCount (This number of resources get displayed, the rest get summarized 'and 5 more', when you click on the summary, a dialog opens with all the items)
- Text (Multi Value Control specific, when specified it's replacing standard Source and Target properties)
- RegularExpression (Any regex expression)
- RegularExpressionErrorMessage (Displayed if value is not formatted according to the RegularExpression)
__Sample Section__

```
<my:Control my:Name="SampleMultivalueControl" my:TypeName="UocCommonMultiValueControl"            my:Caption="{​​​​​​Binding Source=schema, Path=UsageKeyword.DisplayName, Mode=OneWay}​​​​​​" my:Description="{​​​​​​Binding Source=schema, Path=UsageKeyword.Description, Mode=OneWay}​​​​​​" my:RightsLevel="{​​​​​​Binding Source=rights, Path=UsageKeyword}​​​​​​">
    <my:Properties>
        <my:Property my:Name="Required" my:Value="{​​​​​​Binding Source=schema, Path=UsageKeyword.Required}​​​​​​"/>
        <my:Property my:Name="DataType" my:Value="String"/>
        <my:Property my:Name="Source" my:Value="{​​​​​​Binding Source=object, Path=UsageKeyword, Mode=TwoWay}​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​Binding Source=object, Path=UsageKeyword, Mode=TwoWay}​​​​​​"/>
    </my:Properties>
</my:Control>
```


### Control: UocConnectedSystemScopeControl

This control is used for synchronization rule configuration.

### Control: UocData

This is a simple control without UI to transfer values or save values in the background.
__Properties__

- Standard properties (Source, Target, DefaultValue)
- ForceTargetUpdateOnVisible
Default is false, if set to true the control will refresh the target value when it's Visible state changes from false to true.
__Sample Section__

```
<my:Control my:Name="SampleDataControl" my:TypeName="UocData">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="Value or Binding which is stored in the background when saving the resource"/>
        <my:Property my:Name="Target" my:Value="{​​​Binding Source=object, Path=Description}​​​​​​​​​​"/>
    </my:Properties>
</my:Control>

Sample with condition:
<my:Control my:Name="InvisibleDisplayNameControl" my:TypeName="UocData" my:Visible="%EXP_{​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=Class}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​=='User'_END%" >
    <my:Properties>
        <my:Property my:Name="Source" my:Value="NewDisplayName" />
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​" />
    </my:Properties>
</my:Control>
```



### Control: UocDateTimeControl

This is a datepicker, it can work as date, time or datetime control.

__Properties__

- DateTimeFormat (DateTime, DateOnly, TimeOnly) (If using %Today%, use DateOnly)
    - TimeOnly does set Date to 01.01.1970 if it is an DateTime attribute, if it is an String attribute it saves the time in the format hh:mm

- Value (DateTimeControl specific, when specified it's replacing standard Source and Target properties)
__Sample Section__

```
<my:Control my:Name="SampleDateTime" my:TypeName="UocDateTimeControl" my:Caption="Sample Date Time Control" my:Description="This is a datetime sample">
    <my:Properties>
        <my:Property my:Name="DateTimeFormat" my:Value="DateTime"/>
        <my:Property my:Name="Source" my:Value="{​​​​Binding Source=object, Path=EmployeeEndDate}​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=object, Path=EmployeeEndDate}​​​​​​​​​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```


### Control: UocDropDownList

__Properties__

- Checked (Checkbox specific, when specified it's replacing standard Source and Target properties)
- Filter
- ItemSource
    - Option 1: Custom Binding
        - {​​​​​​Binding Source=filter Path=ObjectTypeDescription}​​​​​​ (Displays all Objects from the specified ObjectType in the Path field, Attributes can be modified in Value, Hint, Caption Properties)

    - Option 2: MV Attribute
        -


Selected Value required

Filter UocDropDownList:
```
<my:Control my:Name="SelectedAttribute" my:TypeName="UocDropDownList" my:Caption="{​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=SelectedAttribute.DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:Description="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=SelectedAttribute.Description}​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=SelectedAttribute}​​​​​​​​​​​​​​​​​​​​​​​​​​​">
        <my:Properties>
          <my:Property my:Name="Filter" my:Value="/AttributeTypeDescription"/>
          <my:Property my:Name="CaptionPath" my:Value="DisplayName"/>
          <my:Property my:Name="ValuePath" my:Value="ObjectID"/>
          <my:Property my:Name="HintPath" my:Value="Description"/>
          <my:Property my:Name="SelectedValue" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=SelectedAttribute, Mode=TwoWay}​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
        </my:Properties>
      </my:Control>
```
Cascaded:
```
<my:Control my:Name="BdokGroup" my:TypeName="UocIdentityPicker" my:Caption="{​​​​​​​​Binding Source=schema, Path=BdokGroup.DisplayName}​​​​​​​​" my:Description="">
                <my:Properties>
                    <my:Property my:Name="Required" my:Value="true"/>
                    <my:Property my:Name="Mode" my:Value="SingleResult"/>
                    <my:Property my:Name="ObjectTypes" my:Value="BdokGroup"/>
                    <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName"/>
                    <my:Property my:Name="AttributesToSearch" my:Value="DisplayName"/>
                    <my:Property my:Name="UsageKeywords" my:Value="BdokGroup"/>
                    <my:Property my:Name="ResultObjectType" my:Value="BdokGroup"/>
                    <my:Property my:Name="Value" my:Value="{​​​​​​​​Binding Source=object, Path=BdokGroup, Mode=TwoWay}​​​​​​​​"/>
                </my:Properties>
            </my:Control>
            <my:Control my:Name="Service" my:TypeName="UocDropDownList" my:Caption="{​​​​​​​​Binding Source=schema, Path=Service.DisplayName}​​​​​​​​" my:Description="{​​​​​​​​Binding Source=schema, Path=Service.Description}​​​​​​​​" my:RightsLevel="{​​​​​​​​Binding Source=rights, Path=Service}​​​​​​​​" my:Visible="%EXP_{​​​​​​​​Binding Source=object, Path=BdokGroup/Services, Mode=TwoWay}​​​​​​​​!=''_END%">
                <my:Properties>
                    <my:Property my:Name="Required" my:Value="true"/>
                    <my:Property my:Name="ItemSource" my:Value="{​​​​​​​​Binding Source=object, Path=BdokGroup/Services, Mode=TwoWay}​​​​​​​​"/>
                    <my:Property my:Name="CaptionPath" my:Value="DisplayName"/>
                    <my:Property my:Name="ValuePath" my:Value="ObjectID"/>
                    <my:Property my:Name="HintPath" my:Value="Code"/>
                    <my:Property my:Name="SelectedValue" my:Value="{​​​​​​​​Binding Source=object, Path=Service, Mode=TwoWay}​​​​​​​​"/>
                </my:Properties>
            </my:Control>
```

Option UocDropDownList:
```
<my:Control my:Name="MembershipType" my:TypeName="UocDropDownList" my:Caption="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=MembershipType.DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:Description="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=MembershipType.Description}​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=MembershipType}​​​​​​​​​​​​​​​​​​​​​​​​​​​">
                <my:Options>
                    <my:Option my:Value="Static" my:Caption="Static" my:Hint="Static"/>
                    <my:Option my:Value="Manager" my:Caption="Manager" my:Hint="Manager"/>
                </my:Options>
                <my:Properties>
                    <my:Property my:Name="Required" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=MembershipType.Required}​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
                    <my:Property my:Name="SelectedValue" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=MembershipType, Mode=TwoWay}​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
                </my:Properties>
            </my:Control>
```


### Control: UocFileDownload

This control contains a hyperlink. When the hyperlink is clicked, a__Windows Save File__page appears. The user can save the file to their local drive.

__Properties__

- Value (File Download specific, when specified it's replacing standard Source and Target properties)
- Text (This is an optional, string-type attribute that defines the hyperlink text. The user can specify an explicit string for this property.)
- PromptedFileName (This is an optional, string-type attribute. This is the file name that is suggested to the user when they save the downloaded file.)
__Sample Section__

```
<my:Control my:Name="SampleFileDownload" my:TypeName="UocFileDownload" my:Caption="{​​​Binding Source=schema, Path=ConfigurationData.DisplayName, Mode=OneWay}​​​" my:Description="{​​​Binding Source=schema, Path=ConfigurationData.Description, Mode=OneWay}​​​" my:RightsLevel="{​​​Binding Source=rights, Path=ConfigurationData}​​​">
    <my:Properties>
        <my:Property my:Name="Text" my:Value="Download Dummy xml"/>
        <my:Property my:Name="PromptedFileName" my:Value="DummyXML.xml"/>
        <my:Property my:Name="Value" my:Value="{​​​Binding Source=object, Path=ConfigurationData}​​​"/>
    </my:Properties>
</my:Control>
```


### Control: UocFileUpload

This control contains a text box that displays the location of the local file to be uploaded, a browse file button, and an upload button. When the end user clicks a__Browse__button, a__Windows Open File__window appears. The end user can select one file on their local drive to upload. When the file is selected, the file’s name is shown in the text box.

__Properties__

- Value (File Upload specific, when specified it's replacing standard Source and Target properties)
- ContentType (This is an optional, string-type attribute. This is the data type that the file is saved to on the server. This can be set to__Text__or__Binary__. When the property is missing, the default value is__Binary__.)
- MaxFileSize (This is an optional, string-type attribute.__MaxFileSize__defines how big the uploaded file size can be. By default, if the property is missing, the maximum size is 1  megabyte (MB).) Specifiy the Value in the following format 1 MB: "1"
- PromptedForNoValue (This is an optional, string-type attribute. It defines the text that appears to the user when a file is not being uploaded.)
- AlternateText (This is an optional, string-type property. This property appears as alternative text when the picture cannot be displayed.)
- ImageUrl (Enter the URL of the target picture,http://www.sample.com/picture.png,https://www.sample.com/picture.jpeg, if only file name the file gets loaded from /layoutAssets folder)
- PromptedFileName (This is an optional, string-type attribute. This is the file name that is suggested to the user when they save the downloaded file.)
- AllowedFileTypes (You can specify filetypes: *.gif; *.jpg; *.jpeg; *.png; *.bmp; *.tif; *.tiff)
__Sample Section__

```
<my:Control my:Name="FileUpload" my:TypeName="UocFileUpload" my:Caption="{​​Binding Source=schema, Path=Photo.DisplayName}​​​​​​​​​" my:Description=""  my:RightsLevel="{​​​​​​​​​Binding Source=rights, Path=Photo}​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="MaxHeight" my:Value="100"/>
        <my:Property my:Name="MaxWidth" my:Value="100"/>
        <my:Property my:Name="Required" my:Value="{​​​​​​​​​Binding Source=schema, Path=Photo.Required}​​​​​​​​​"/>
        <my:Property my:Name="ContentType" my:Value="Image"/>
        <my:Property my:Name="AllowedFileTypes" my:Value="*.gif; *.jpg; *.jpeg; *.png; *.bmp; *.tif; *.tiff"/>
        <my:Property my:Name="ImageUrl" my:Value="user/ic_person.png"/>
        <my:Property my:Name="Value" my:Value="{​​​​​​​​​Binding Source=object, Path=Photo, Mode=TwoWay}​​​​​​​​​"/>
        <my:Property my:Name="PromptForNoValue" my:Value="%SYMBOL_PhotoPromptForNoValueCaption_END%"/>
        <my:Property my:Name="AlternateText" my:Value="{​​​​​​​​​Binding Source=schema, Path=Photo.DisplayName}​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```



### Control: UocFilterBuilder

This is a simple control to create XPath filters with a graphical user interface. It supports most of the XPath Syntax. If used in Sets or Groups the Filter has to be wrapped in the appropriate XML enclosure to work in the FIMService, this can be done by using the %FILTER_{​​​​Binding Source=object, Path=Filter}​​​​_END% expression.
__Properties__

- Standard properties (Source, Target, DefaultValue)
- PermittedObjectTypes
This is an optional, string-type property, by default all resource types are available.This defines a list of resource types to be shown in the select statement of a filter builder. The string is in the format of ResourceTypeA, ResourceTypeB, where each resource type is separated by a comma ','.
- PermittedAttributeTypes
This is an optional, string-type property, by default all attribute types are available.This defines a list of attribute types to be shown in the select statement of a filter builder. The string is in the format of AttributeA, AttributeB, where each resource type is separated by a comma ','.
- AllEligibleResourcesFilterOption
This is an optional, boolean-type property, by default it is set to false. If set to true the filterbuilder will show the option "All eligible resources" and automatically select the filter to only include object from ObjectType 'Person' and 'Group' without showing this in the filterbuilder UI. Therefore it is possible to still define nested filters in addition to this automatic ObjectType selection. If the group is created with such an filter it will shop up in the Filterbuilder even when this option is set to false.
__Sample Section__

```
<my:Control my:Name="SampleFilterBuilder" my:TypeName="UocFilterBuilder" my:Caption="{​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=Filter.DisplayName}​​​​​​​​​​​​​​​​​​" my:Description="{​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=Filter.Description}​​​​​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=object, Path=Filter}​​​​​​​​​​​​​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=object, Path=Filter}​​​​​​​​​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```




### Control: UocHyperLink

This is a simple hyperlink control. You can use this control to display information as a hyperlink.

__Properties__

- Text (This is an optional, string-type property. You use this property to define the text that appears as the hyperlink.)
- NavigateUrl(This is an optional, string-type property. You use this property to define the full-path URL that the hyperlink links to. This is mutually exclusive with__ObjectReference__property (below).)
- ObjectReference (This is an optional, reference-type property. If a valid resource is referenced by the GUID that is defined in this property, the hyperlink provides the end user a way to access the resource. This is mutually exclusive with the__NavigateUrl__property (above).)

__Sample Section__


```
<my:Control my:Name="SampleHyperlink" my:TypeName="UocHyperLink" my:Caption="My Hyperlink">
    <my:Properties>
        <my:Property my:Name="Text" my:Value="Go To Microsoft"/>
        <my:Property my:Name="NavigateUrl" my:Value="http://www.microsoft.com/"/>
    </my:Properties>
</my:Control>

<my:Control my:Name="SampleHyperlink" my:TypeName="UocHyperLink" my:Caption="My Hyperlink">
    <my:Properties>
        <my:Property my:Name="ObjectReference" my:Value="{Binding Source=object, Path=Creator}"/>
        <my:Property my:Name="Text" my:Value="{Binding Source=object, Path=Creator/DisplayName}"/>
    </my:Properties>
</my:Control>
```

### Control: UocIdentityPicker

This control consists of an optional__Browse__dialog and an intelligent resolve box. The__Resolve__box consists of an text box to enter the identity, all identities found will then appear in an dropdown area, and a__Browse__button to prompt a pop-up__Browse__dialog. The__Browse__window makes it possible for the user to select identities through a list-view control. The selected identity from the__Browse__window is reflected in the__Resolve__box.

__Properties__

- Value
- UsageKeywords
- Filter
- ResultObjectType
- Mode(Required when using Multivalue attributes)
- AttributesToSearch
- ColumnsToDisplay
- Rows
- MainSearchScreenText
- AllowedSelection
- AllowedSelectionErrorMessage
- ShowButton
- AutocompleteFilter
- ListViewAddTitle
- PreviewObjectCount
__Sample Section Single Value__

```
<my:Control my:Name="SingleSelectionIdentityPicker" my:TypeName="UocIdentityPicker" my:Caption="A Single Selection Identity Picker" my:Description="The user is allowed to select only one entry here." my:RightsLevel="{​Binding Source=rights, Path=Manager}​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Required" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=Manager.Required}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
        <my:Property my:Name="Mode" my:Value="SingleResult" />
        <!--Columns displayed in list view in pop-up window-->
        <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName, ObjectType" />
        <!--Identities will be resolved against following attribute in the resolve textbox when resolve button is clicked.-->
        <my:Property my:Name="AttributesToSearch" my:Value="DisplayName, AccountName" />
        <!--single valued reference type attribute is used to bind the control-->
        <my:Property my:Name="Value" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=Manager , Mode=TwoWay}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​" />
        <!--Scoping the list explicitly to All Persons name contains letter "e"-->
        <my:Property my:Name="Filter" my:Value="/Person[contains(JobTitle, 'Manager')]"/>
        <!--Result object type specify the type is Person-->
        <my:Property my:Name="ResultObjectType" my:Value="Person"/>
        <my:Property my:Name="ListViewTitle" my:Value="Select only one entry" />
        <my:Property my:Name="PreviewTitle" my:Value="Entry selected:" />
    </my:Properties>
</my:Control>
```
__Sample Section Multi Value__

```
<my:Control my:Name="multiSelectionIdentityPicker" my:TypeName="UocIdentityPicker" my:Caption="A multi Selection Identity Picker" my:Description="The user is allowed to select more than one entry here" my:RightsLevel="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=ExplicitMember}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Required" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=ExplicitMember.Required}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
        <my:Property my:Name="Mode" my:Value="MultipleResult" />
        <my:Property my:Name="Rows" my:Value="10" />
        <!--There are existing search scopes that has key word "Person" and "Group" use both sets of search scopes here.-->
        <my:Property my:Name="UsageKeywords" my:Value="Person,Group"/>
        <!--Columns displayed in list view in pop-up window-->
        <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName, ObjectType" />
        <!--Identities will be resolved against following attribute in the resolve textbox when resolve button is clicked.-->
        <my:Property my:Name="AttributesToSearch" my:Value="DisplayName, AccountName" />
        <!--multi valued reference type attribute is used to bind the control-->
        <my:Property my:Name="Value" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=ExplicitMember , Mode=TwoWay}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​" />
        <my:Property my:Name="ResultObjectType" my:Value="Resource"/>
        <my:Property my:Name="ListViewTitle" my:Value="Select multiple entries" />
        <my:Property my:Name="PreviewTitle" my:Value="Entries selected" />
    </my:Properties>
</my:Control>
```

<<<CANNOT CONVERT h2>>>### No Display Name Object

If the referenced Object is shown as⟨ No Display Name ⟩ the current user either has no rights to read the object or the displayname of the object. Minimum permissions required to see the referenced objects displayname are__Read__permissions for following attributes of the referenced object:__ObjectType, ObjectID, DisplayName__.
​​​​​​​![](img-43-ef36dca3ffe040b29ec4d90054dbad30.png)





### Control: UocLabel

This is a simple, read-only, text label control. We recommend that this control be used to display read-only data
__Properties__

- Text (Value is displayed in the label, when specified it's replacing standard Source properties)
- TextstyleBold (Boolean)
- TextstyleItalic (Boolean)
__Sample Section__
```
<my:Control my:Name="SampleLabel" my:TypeName="UocLabel">
    <my:Properties>
        <my:Property my:Name="Text" my:Value="This is a label."/>
    </my:Properties>
</my:Control>
```


### Control: UocListView

UocListView controls do not work in Create Dialog Configurations, because searching objects via XPath Filter does not work because the underlying object is not available in the database.

__Properties__

- ResultObjectType (By default it is the generic Resource object type)
- ActionBarResources (, delimited list of keywords for action bar resources)
- ShowTitleBar
- ListViewTitle
- MainSearchScreenText
- ListViewAddTitle
- ListFilter (Filter used to show result set)
- EnableSelection
- SingleSelection
- PageSize
- Filter (Filter used in manage dialog)
__Optional Properties__

- EmptyResultText (Custom empty result text displayed when result set is empty.)
- ShowRefreshButton (If true the action bar will be displayed including a refresh button which refreshs the lists data.)
__Old properties without function__


- ShowPreview (not required in identity director)
- ShowSearchControl (can be done by specifying defaultFilter in ActionBarResources property)
- ItemClickBehavior (not required in identity director)
- ShowActionBar (action bar is automatically displayed as soos as an action bar configuration is specified in other properties)

```
<my:Control my:Name="RequestList" my:TypeName="UocListView" my:ExpandArea="true" my:Caption="Requests" my:Description="Current Membership Requests" my:RightsLevel="{​​​​​​​Binding Source=rights, Path=DisplayName}​​​​​​​">    <my:Properties>
        <my:Property my:Name="ColumnsToDisplay" my:Value="MembershipRequestRole,MembershipRequestType,MembershipRequestCostcenter,MembershipRequestValidFrom,MembershipRequestValidTo"/>
        <my:Property my:Name="ReadOnly" my:Value="true"/>
        <my:Property my:Name="ListFilter" my:Value="/MembershipRequest[MembershipRequestUser='%ObjectID%']"/>
        <my:Property my:Name="ResultObjectType" my:Value="MembershipRequest"/>
        <my:Property my:Name="PageSize" my:Value="10"/>
        <my:Property my:Name="ShowTitleBar" my:Value="false"/>
        <my:Property my:Name="ShowPreview" my:Value="false"/>
        <my:Property my:Name="ShowSearchControl" my:Value="false"/>
        <my:Property my:Name="SingleSelection" my:Value="true"/>
        <my:Property my:Name="ListViewTitle" my:Value="Requests"/>
        <my:Property my:Name="EnableSelection" my:Value="false"/>
        <my:Property my:Name="ShowActionBar" my:Value="true"/>
        <my:Property my:Name="ActionBarResources" my:Value="RequestActionRCDC"/>
    </my:Properties>
</my:Control>
```


### Control: UocMarkdownArea

This is a simple control to show formatted text in the UI, is read only. It utilizes the MarkDown languages. Many of the formatting features can be seen in the sample section
__Properties__

- Only standard properties (Source)
__Sample Section__

```
<my:Control my:Name="SampleMarkdown" my:TypeName="UocMarkdownArea" my:Caption="My Markdown Area">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="
# Heading._.
._.
## Sub-heading._.
._.
### Another deeper heading._.
 ._.
Paragraphs are separated._.
by a blank line.._.
._.
Two spaces at the end of a line leave a  ._.
line break.._.
._.
Text attributes _italic_, *italic*, __bold__, **bold**, &lt;b&gt;not bold&lt;/b&gt;`monospace`.._.
._.
Horizontal rule:._.
._.
---._.
._.
Bullet list:._.
._.
  * apples._.
  * oranges._.
  * pears._.
._.
Numbered list:._.
._.
  1. apples._.
  2. oranges._.
  3. pears._.
._.
A [link](http://example.com).._.
&lt;script&gt;alert('xss');&lt;/script&gt;._.
._.
hello &lt;a name='n' href='javascript:alert(\'xss\')'&gt;*you*&lt;/a&gt;._.
._.
[some text](javascript:alert('xss'))._.
._.
&gt; hello &lt;a name='n'._.
&gt; href='javascript:alert(\'xss\')'&gt;*you*&lt;/a&gt;._.
._.
The end. :D
        "/>
    </my:Properties>
</my:Control>
```




### Control: UocMultiSelect

multiselect checkbox (similar to old actiontype in mpr), configuration same as dropdown

__Sample Section__

```
<my:Control my:Name="ActionType" my:TypeName="UocMultiSelect" my:Caption="{Binding Source=schema, Path=ActionType.DisplayName}" my:Description="{Binding Source=schema, Path=ActionType.Description}" my:RightsLevel="{Binding Source=rights, Path=ActionType}">
    <my:Options>
        <my:Option my:Value="Create" my:Caption="%SYMBOL_ActionCreate_END%" my:Hint="%SYMBOL_ActionCreateHint_END%"/>
        <my:Option my:Value="Read" my:Caption="%SYMBOL_ActionRead_END%" my:Hint="%SYMBOL_ActionReadHint_END%"/>
        <my:Option my:Value="Delete" my:Caption="%SYMBOL_ActionDelete_END%" my:Hint="%SYMBOL_ActionDeleteHint_END%"/>
        <my:Option my:Value="Modify" my:Caption="%SYMBOL_ActionModify_END%" my:Hint="%SYMBOL_ActionModifyHint_END%"/>
        <my:Option my:Value="Add" my:Caption="%SYMBOL_ActionAdd_END%" my:Hint="%SYMBOL_ActionAddHint_END%"/>
        <my:Option my:Value="Remove" my:Caption="%SYMBOL_ActionRemove_END%" my:Hint="%SYMBOL_ActionRemoveHint_END%"/>
    </my:Options>
    <my:Properties>
        <my:Property my:Name="ValuePath" my:Value="Value"/>
        <my:Property my:Name="CaptionPath" my:Value="Caption"/>
        <my:Property my:Name="HintPath" my:Value="Hint"/>
        <my:Property my:Name="SelectedValue" my:Value="{Binding Source=object, Path=ActionType}"/>
    </my:Properties>
</my:Control>
```












### Control: UocNumericBox

This is a simple text box that takes integer values

__Properties__

- MinValue (The minimum value which is possible)
- MaxValue (The maximum value which is possible)
- Value (Numeric Box specific, when specified it's replacing standard Source and Target properties)
__Sample Section__

```
<my:Control my:Name="SampleNumericBox" my:TypeName="UocNumericBox" my:Caption="This is a sample numeric box">
    <my:Properties>
        <my:Property my:Name="MinValue" my:Value="1"/>
        <my:Property my:Name="MaxValue" my:Value="100"/>
        <my:Property my:Name="DefaultValue" my:Value="1"/>
        <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=MailboxQuota}"/>
        <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=MailboxQuota}"/>
    </my:Properties>
</my:Control>
```


### Control: UocOutboundScopeFilterControl


This control is used for synchronization rule configuration. Estimated release in Dec 18.

### Control: UocPictureBox

This control is used to render picture, binary-type data. The picture can be rendered either by a provided image URL, binary-type data, an image file from /layoutAssets folder, or the attribute source that contains picture-type data.
__Properties__

- MaxHeight (This is an optional, string type-property. It defines the maximum height of the image to be rendered in pixels.)
- MaxWidth (This is an optional, string-type property. It defines the maximum width of the image to be rendered in pixels.)
- ImageData (This is a binary-type property. Use this property to bind a data source with the displayed image. The bound data source has to be of binary. You can also use this field to explicitly set a picture by providing data in byte[] format.)
- ImageResource (This is an optional, binary-type property.)
- ImageUrl (Enter the URL of the target picture,http://www.sample.com/picture.png,https://www.sample.com/picture.jpeg, if only file name the file gets loaded from /layoutAssets folder)
- AlternativeText/AlternateText (This is an optional, string-type property. This property appears as alternative text when the picture cannot be displayed.)
__Sample Section__

```
<my:Control my:Name="SamplePictureBox" my:TypeName="UocPictureBox" my:RightsLevel="{Binding Source=rights, Path=Photo}">
    <my:Properties>
        <my:Property my:Name="MaxHeight" my:Value="100" />
        <my:Property my:Name="MaxWidth" my:Value="100" />
        <my:Property my:Name="ImageData" my:Value="{Binding Source=object, Path=Photo}" />
    </my:Properties>
</my:Control>
```




### Control: UocProcessDesigner

Workflow Designer control - can be used to create MIMWAL workflows.
__Properties__

- Standard properties (Source, Target, DefaultValue)
- XOML (Attribute where the workflow definition will be saved)
- RequestPhase (Input if this is an Action, Authorization or Authentication workflow)
__Sample Section__

```
<my:Control my:Name="XOML" my:TypeName="UocProcessDesigner" my:Caption="{​​​Binding Source=schema, Path=XOML.DisplayName}​​​" my:Description="{​​​Binding Source=schema, Path=XOML.Description}​​​" my:RightsLevel="{​​​Binding Source=rights, Path=XOML}​​​">
  <my:Properties>
    <my:Property my:Name="RequestPhase" my:Value="{​​​Binding Source=object, Path=RequestPhase, Mode=OneWay}​​​"/>
    <my:Property my:Name="XOML" my:Value="{​​​Binding Source=object, Path=XOML, Mode=TwoWay}​​​"/>
  </my:Properties>
</my:Control>
```



### Control: UocRadioButtonList

__Properties__

- Standard properties (Source, Target, DefaultValue)
Does not work with True, False and Boolean attributes - use UocSimpleRadioButton in this case.

__Options__

- my:Value (this value will be saved to the attribute)
- my:Caption (this value will be shown in the user interface as option)
- my:Hint (this value will be shown in the user interface when hovering with the mouse over the option)


__Sample Section__

```
<my:Control my:Name="EmployeeStatus"
                        my:TypeName="UocRadioButtonList"
                        my:Caption="{​​​​​​​Binding Source=schema, Path=EmployeeStatus.DisplayName}​​​​​​​"
                        my:Description="{​​​​​​​Binding Source=schema, Path=EmployeeStatus.Description}​​​​​​​​​​​​​​"
                        my:RightsLevel="{​​​​​​​​​​​​​​Binding Source=rights, Path=EmployeeStatus}​​​​​​​​​​​​​​">
    <my:Options>
        <my:Option my:Value="enabled"
                               my:Caption="Set AD User to enabled"
                               my:Hint=""/>
        <my:Option my:Value="disabled"
                               my:Caption="Set AD User to disabled"
                               my:Hint=""/>
    </my:Options>
    <my:Properties>
        <my:Property my:Name="Required"
                                         my:Value="false"/>
        <my:Property my:Name="ValuePath"
                                 my:Value="Value"/>
        <my:Property my:Name="CaptionPath"
                                 my:Value="Caption"/>
        <my:Property my:Name="HintPath"
                                 my:Value="Hint"/>
        <my:Property my:Name="SelectedValue"
                                 my:Value="{​​​​​​​​​​​​​​Binding Source=object, Path=EmployeeStatus}​​​​​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```

















### Control: UocRelationshipCriteriaControl

This control is used for synchronization rule configuration.

### Control: UocRequestSummary

read only - takes request objectid as Source and displays summary

### Control: UocSimpleRadioButton

This is a simple, option-button control. The use of this control is similar to a simple check box. There are two option buttons, showing side by side with the text labeling.

__Properties__

- SelectedItem (Simple Radio Button specific, when specified it's replacing standard Source and Target properties)
- TrueText (This is an optional, string-type property. This is the text that appears when the option button is selected.)
- FalseText (This is an optional, string-type property. This is the text that appears when the option button is not selected.)
__Sample Section__

```
<my:Control my:Name="SampleSimpleRadioButton" my:TypeName="UocSimpleRadioButton" my:Caption="{​​​​Binding Source=schema, Path=ABooleanAttribute.DisplayName}​​​​" my:Description="{​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=ABooleanAttribute.Description}​​​​​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=ABooleanAttribute}​​​​​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Required" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=ABooleanAttribute.Required}​​​​​​​​​​​​​​​​​​" />
        <my:Property my:Name="FalseText" my:Value="False"/>
        <my:Property my:Name="TrueText" my:Value="True"/>
        <my:Property my:Name="SelectedItem" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=object, Path=ABooleanAttribute, Mode=TwoWay}​​​​​​​​​​​​​​​​​​" />
    </my:Properties>
</my:Control>
```




### Control: UocSlider

This control is used to display a slider for any kind of numeric values

__Properties__

- MinValue (The minimum value which is possible)
- MaxValue (The maximum value which is possible)
- StepSize (The stepsize which the slider is using)
- Postfix (A string-type value which is appended to the number in the UI)
__Sample Section__

```
<my:Control my:Name="SampleSlider" my:TypeName="UocSlider" my:Caption="This is a sample slider">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="{​​​​​​Binding Source=object, Path=MailboxQuota}​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​Binding Source=object, Path=MailboxQuota}​​​​​​"/>
        <my:Property my:Name="MinValue" my:Value="30"/>
        <my:Property my:Name="MaxValue" my:Value="3000"/>
        <my:Property my:Name="StepSize" my:Value="10"/>
        <my:Property my:Name="Postfix" my:Value="MB"/>
    </my:Properties>
</my:Control>
```


### Control: UocSyncRuleParameterControl

This control is used for synchronization rule configuration.

### Control: UocTextBox

__Properties__

- Text (Textbox specific, when specified it's replacing standard Source and Target properties)
- RegularExpression (Any regex expression)
- RegularExpressionErrorMessage (Displayed if value is not formatted according to the RegularExpression)
- MaxLength (Maximum character length)
- UniquenessValidationXPath (Specify any xpath to check for uniqueness)%VALUE%
- UniquenessErrorMessage (Displayed if value is not unique according to the UniquenessValidationXPath)
- Rows (Rows of the textbox, default is 1)
__Sample Section__
```
Default
<my:Control my:Name="DisplayName" my:TypeName="UocTextBox" my:Caption="{​​​​​​​Binding Source=schema, Path=DisplayName.DisplayName}​​​​​​​" my:Description="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=DisplayName.Description}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Text" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
    </my:Properties>
</my:Control>

With Uniqueness Check
<my:Control my:Name="DisplayName" my:TypeName="UocTextBox" my:Caption="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=DisplayName.DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:Description="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=DisplayName.Description}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="UniquenessValidationXPath" my:Value="/Person[UniqueAddresses='%VALUE%']"/>
        <my:Property my:Name="UniquenessErrorMessage" my:Value="%SYMBOL_UPNUniquenessErrorMessage_END%"/>
        <my:Property my:Name="Text" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```


First control is configured as stated above, second one is read only.
![](img-11-50df20e8467240ecaad2177208be3cd3.png)





### Control: UocSummary

__Properties__

- FilteredAttributes (This is an optional, string-type property, by default all attributes are shown in the summary.This defines a list of attribute types not to be shown in the summary. The string is in the format of AttributeTypeA, AttributeTypeB, where each resource type is separated by a comma ',')
__Sample Section__
```
<my:Control my:Name="summaryControl" my:TypeName="UocHtmlSummary">
    <my:Properties>
        <my:Property my:Name="FilteredAttributes" my:Value="Class"/>
    </my:Properties>
</my:Control>
```
