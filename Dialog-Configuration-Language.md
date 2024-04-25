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