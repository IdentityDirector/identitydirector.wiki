__Properties__

- Default properties
__Sample Section__
```
<my:Control my:Name="Icon" my:TypeName="UocIcon" my:Caption="{​​​​​​​Binding Source=schema, Path=Icon.DisplayName}​​​​​​​" my:Description="{​​​​​​​​​​​​​​Binding Source=schema, Path=Icon.Description}​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​Binding Source=rights, Path=Icon}​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="{​​​​​​​​​​​​​​Binding Source=object, Path=Icon}​​​​​​​​​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​​​​​Binding Source=object, Path=Icon}​​​​​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```