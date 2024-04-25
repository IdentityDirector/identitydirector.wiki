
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
![img-11-50df20e8467240ecaad2177208be3cd3](https://github.com/manuelkirsch/identitydirector/assets/14841731/1703ef55-2fbc-496f-b710-9b0801080a09)