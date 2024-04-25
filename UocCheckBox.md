
## Properties
- Default Properties
- Checked (Checkbox specific, when specified it's replacing the standard Source and Target properties, acting as both)
- Text (Optional text attribute, text is shown on the right of the check box)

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
### Standard Checkbox with required value and default value
utilizes DisplayName, Description and Access Rights from MIM Service. Is set as required and is false by default. Uses legacy 'Checked' property instead of 'Source' and 'Target'.
```
<my:Control my:Name="GrantRight" my:TypeName="UocCheckBox" my:Caption="{Binding Source=schema, Path=GrantRight.DisplayName}" my:Description="{Binding Source=schema, Path=GrantRight.Description}" my:RightsLevel="{Binding Source=rights, Path=GrantRight}">
	<my:Properties>
		<my:Property my:Name="Required" my:Value="true"/>
		<my:Property my:Name="DefaultValue" my:Value="false"/>
		<my:Property my:Name="Text" my:Value="{Binding Source=schema, Path=GrantRight.DisplayName}"/>
		<my:Property my:Name="Checked" my:Value="{Binding Source=object, Path=GrantRight}"/>
	</my:Properties>
</my:Control>
```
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

### Checkbox with Text
utilizes DisplayName, Description and Access Rights from MIM Service. Uses attribute DisplayName as additional Text for the control.
```
<my:Control my:Name="GrantRight" my:TypeName="UocCheckBox" my:Caption="{Binding Source=schema, Path=GrantRight.DisplayName}" my:Description="{Binding Source=schema, Path=GrantRight.Description}" my:RightsLevel="{Binding Source=rights, Path=GrantRight}">
	<my:Properties>
		<my:Property my:Name="Text" my:Value="{Binding Source=schema, Path=GrantRight.DisplayName}"/>
		<my:Property my:Name="Source" my:Value="{Binding Source=object, Path=GrantRight}"/>
		<my:Property my:Name="Target" my:Value="{Binding Source=object, Path=GrantRight}"/>
	</my:Properties>
</my:Control>
```