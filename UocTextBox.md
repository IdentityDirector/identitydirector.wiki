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

### Standard Textbox
utilizes DisplayName, Description and Access Rights from MIM Service.
```
<my:Control my:Name="LastName" my:TypeName="UocTextBox" my:Caption="{Binding Source=schema, Path=LastName.DisplayName}" my:Description="{Binding Source=schema, Path=LastName.Description}" my:RightsLevel="{Binding Source=rights, Path=LastName}">
	<my:Properties>
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=LastName}" />
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=LastName}" />
	</my:Properties>
</my:Control>
```

### Standard Textbox Read Only
```
code
```

### Standard Textbox With Required Value With Uniqueness Check
```
code
```

### Standard Textbox With Regular Expression Check
```
code
```

### Standard Textbox With MaxLength
```
code
```

### Textarea with 3 rows

```
code
```