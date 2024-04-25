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
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/21c3aba3-9b08-40f1-879d-091267f36102)

### Standard Textbox Read Only
```
<my:Control my:Name="LastName" my:TypeName="UocTextBox" my:Caption="{Binding Source=schema, Path=LastName.DisplayName}" my:Description="{Binding Source=schema, Path=LastName.Description}" my:RightsLevel="{Binding Source=rights, Path=LastName}">
	<my:Properties>
		<my:Property my:Name="ReadOnly" my:Value="true" />
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=LastName}" />
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=LastName}" />
	</my:Properties>
</my:Control>
```
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/58dd85f6-912a-4f9e-94ae-75e9d6d7871a)

### Standard Textbox With Required Value With Uniqueness Check
```
<my:Control my:Name="LastName" my:TypeName="UocTextBox" my:Caption="{Binding Source=schema, Path=LastName.DisplayName}" my:Description="{Binding Source=schema, Path=LastName.Description}" my:RightsLevel="{Binding Source=rights, Path=LastName}">
	<my:Properties>
		<my:Property my:Name="Required" my:Value="true" />
		<my:Property my:Name="UniquenessValidationXPath" my:Value="/Person[LastName='%VALUE%']" />
		<my:Property my:Name="UniquenessErrorMessage" my:Value="There is already a person with this lastname, only one person is allowed." />
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=LastName}" />
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=LastName}" />
	</my:Properties>
</my:Control>
```
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/3e51dd50-5b14-425d-8f72-f2e996904678)

### Standard Textbox With Regular Expression Check
```
<my:Control my:Name="LastName" my:TypeName="UocTextBox" my:Caption="{Binding Source=schema, Path=LastName.DisplayName}" my:Description="{Binding Source=schema, Path=LastName.Description}" my:RightsLevel="{Binding Source=rights, Path=LastName}">
	<my:Properties>
		<my:Property my:Name="RegularExpression" my:Value="^[a-z0-9]$" />
		<my:Property my:Name="RegularExpressionErrorMessage" my:Value="Only lower case letters and numbers from 0-9 are allowed." />
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=LastName}" />
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=LastName}" />
	</my:Properties>
</my:Control>
```
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/db7403d3-1e95-4e12-9ddc-3360427fd4db)

### Standard Textbox With MaxLength
```
<my:Control my:Name="LastName" my:TypeName="UocTextBox" my:Caption="{Binding Source=schema, Path=LastName.DisplayName}" my:Description="{Binding Source=schema, Path=LastName.Description}" my:RightsLevel="{Binding Source=rights, Path=LastName}">
	<my:Properties>
		<my:Property my:Name="MaxLength" my:Value="20" />
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=LastName}" />
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=LastName}" />
	</my:Properties>
</my:Control>
```
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/47bf4bda-fbde-4107-ada1-591613eaba8a)
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/d30d1a53-172f-4c69-a584-5285cdc2c8aa)

### Textarea with 3 rows

```
<my:Control my:Name="LastName" my:TypeName="UocTextBox" my:Caption="{Binding Source=schema, Path=LastName.DisplayName}" my:Description="{Binding Source=schema, Path=LastName.Description}" my:RightsLevel="{Binding Source=rights, Path=LastName}">
	<my:Properties>
		<my:Property my:Name="Rows" my:Value="3" />
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=LastName}" />
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=LastName}" />
	</my:Properties>
</my:Control>
```
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/5acbcdf2-03b8-49c4-b090-6f320e61a8d3)
