This is a simple, read-only, text label control. We recommend that this control be used to display read-only data
__Properties__

- Text (Value is displayed in the label, when specified it's replacing standard Source properties)
- TextstyleBold (Boolean)
- TextstyleItalic (Boolean)
__Sample Section__
```
<my:Control my:Name="SampleLabel" my:TypeName="UocLabel">
    <my:Properties>
        <my:Property my:Name="Text" my:Value="This is a label."/>
    </my:Properties>
</my:Control>
```