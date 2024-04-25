## DisplayName / Description Localization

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

## StringResources Localization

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