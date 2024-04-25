
This is a simple, option-button control. The use of this control is similar to a simple check box. There are two option buttons, showing side by side with the text labeling.

__Properties__

- SelectedItem (Simple Radio Button specific, when specified it's replacing standard Source and Target properties)
- TrueText (This is an optional, string-type property. This is the text that appears when the option button is selected.)
- FalseText (This is an optional, string-type property. This is the text that appears when the option button is not selected.)
__Sample Section__

```
<my:Control my:Name="SampleSimpleRadioButton" my:TypeName="UocSimpleRadioButton" my:Caption="{​​​​Binding Source=schema, Path=ABooleanAttribute.DisplayName}​​​​" my:Description="{​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=ABooleanAttribute.Description}​​​​​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=ABooleanAttribute}​​​​​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Required" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=ABooleanAttribute.Required}​​​​​​​​​​​​​​​​​​" />
        <my:Property my:Name="FalseText" my:Value="False"/>
        <my:Property my:Name="TrueText" my:Value="True"/>
        <my:Property my:Name="SelectedItem" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=object, Path=ABooleanAttribute, Mode=TwoWay}​​​​​​​​​​​​​​​​​​" />
    </my:Properties>
</my:Control>
```
