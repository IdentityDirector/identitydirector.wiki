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

