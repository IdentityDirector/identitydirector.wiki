This is a simple text box that supports string-type input. We recommend that you use this control to bind with string-type data.
## Properties
- Default Properties

Name|Description|
----|-----------|
Text|Textbox specific, when specified it's replacing standard Source and Target properties, acting as both|
RegularExpression|optional, any regex expression|
RegularExpressionErrorMessage|optional, displayed if value is not formatted according to the RegularExpression|
MaxLength|optional, maximum character length|
UniquenessValidationXPath|optional, specify any xpath to check for uniqueness, use %VALUE% as Value placeholder|
UniquenessErrorMessage|optional, displayed if value is not unique according to the UniquenessValidationXPath|
Rows|optional, Rows of the textbox, default is 1, if greater than 1 a textarea instead of a textbox is used|

### Deprecated Properties which are not used
Name|Description|
----|-----------|
Columns|This is an optional, integer-type property. This property defines the width of the text box in character units. The default value is 20 characters.|
Wrap|This is an optional, Boolean-type property. By setting the value of this property to true, the user enables the Word Wrap feature in the text box. The default value of this property is set to true.|
## Sample Section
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