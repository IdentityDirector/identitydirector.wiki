__Properties__

- Default properties
__Sample Section__
```
<my:Control my:Name="Color" my:TypeName="UocColorPicker" my:Caption="{​​​Binding Source=schema, Path=Color.DisplayName}​​​​​​​​​​" my:Description="{​​​​​​​​​​Binding Source=schema, Path=Color.Description}​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​Binding Source=rights, Path=Color}​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="{​​​​​​​​​​Binding Source=object, Path=Color}​​​​​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​Binding Source=object, Path=Color}​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```