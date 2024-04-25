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