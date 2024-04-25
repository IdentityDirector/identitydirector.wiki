This is a simple check-box control. We recommend that the user binds this control with Boolean-type data.
## Properties
- Default Properties

Name|Description|
----|-----------|
Checked|Checkbox specific, when specified it's replacing the standard Source and Target properties, acting as both|
Text|Optional text attribute, text is shown on the right of the check box, if not specified the caption will be shown.|

## Sample Section
### Standard Checkbox
utilizes DisplayName, Description and Access Rights from MIM Service.
```
<my:Control my:Name="GrantRight" my:TypeName="UocCheckBox" my:Caption="{Binding Source=schema, Path=GrantRight.DisplayName}" my:Description="{Binding Source=schema, Path=GrantRight.Description}" my:RightsLevel="{Binding Source=rights, Path=GrantRight}">
	<my:Properties>
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=GrantRight}"/>
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=GrantRight}"/>
	</my:Properties>
</my:Control>
```
Screenshots with true, false and null value.

![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/343862fd-1b6a-4c2a-a61b-1030b95b3901)
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/af7bf4cf-e556-4f54-ad15-67a2d97d9c10)
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/2946b908-e9f6-4b65-8749-dc8b926edc6b)


### Standard Checkbox with required value and default value
utilizes DisplayName, Description and Access Rights from MIM Service. Is set as required and is false by default. Uses legacy 'Checked' property instead of 'Source' and 'Target'.
```
<my:Control my:Name="GrantRight" my:TypeName="UocCheckBox" my:Caption="{Binding Source=schema, Path=GrantRight.DisplayName}" my:Description="{Binding Source=schema, Path=GrantRight.Description}" my:RightsLevel="{Binding Source=rights, Path=GrantRight}">
	<my:Properties>
		<my:Property my:Name="Required" my:Value="true"/>
		<my:Property my:Name="DefaultValue" my:Value="false"/>
		<my:Property my:Name="Checked" my:Value="{Binding Source=object, Path=GrantRight}"/>
	</my:Properties>
</my:Control>
```
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/4369eda7-b3b1-4a48-8f31-7baebd5853b9)

### Read Only Checkbox
utilizes DisplayName, Description and Access Rights from MIM Service. Is set to read only, Target Property would not be necessary.
```
<my:Control my:Name="GrantRight" my:TypeName="UocCheckBox" my:Caption="{Binding Source=schema, Path=GrantRight.DisplayName}" my:Description="{Binding Source=schema, Path=GrantRight.Description}" my:RightsLevel="{Binding Source=rights, Path=GrantRight}">
	<my:Properties>
		<my:Property my:Name="ReadOnly" my:Value="true"/>
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=GrantRight}"/>
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=GrantRight}"/>
	</my:Properties>
</my:Control>
```
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/4440486b-d12a-41a6-b3c4-0fd84716b067)

### Checkbox with Custom Text
utilizes DisplayName, Description and Access Rights from MIM Service. Uses attribute DisplayName as additional Text for the control.
```
<my:Control my:Name="GrantRight" my:TypeName="UocCheckBox" my:Caption="{Binding Source=schema, Path=GrantRight.DisplayName}" my:Description="{Binding Source=schema, Path=GrantRight.Description}" my:RightsLevel="{Binding Source=rights, Path=GrantRight}">
	<my:Properties>
		<my:Property my:Name="Text" my:Value="custom text"/>
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=GrantRight}"/>
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=GrantRight}"/>
	</my:Properties>
</my:Control>
```
![image](https://github.com/manuelkirsch/identitydirector/assets/14841731/bfb7688f-2478-46b6-80a9-4acb8db6efdc)
