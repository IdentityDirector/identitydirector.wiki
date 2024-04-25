Workflow Designer control - can be used to create MIMWAL workflows.
__Properties__

- Standard properties (Source, Target, DefaultValue)
- XOML (Attribute where the workflow definition will be saved)
- RequestPhase (Input if this is an Action, Authorization or Authentication workflow)
__Sample Section__

```
<my:Control my:Name="XOML" my:TypeName="UocProcessDesigner" my:Caption="{​​​Binding Source=schema, Path=XOML.DisplayName}​​​" my:Description="{​​​Binding Source=schema, Path=XOML.Description}​​​" my:RightsLevel="{​​​Binding Source=rights, Path=XOML}​​​">
  <my:Properties>
    <my:Property my:Name="RequestPhase" my:Value="{​​​Binding Source=object, Path=RequestPhase, Mode=OneWay}​​​"/>
    <my:Property my:Name="XOML" my:Value="{​​​Binding Source=object, Path=XOML, Mode=TwoWay}​​​"/>
  </my:Properties>
</my:Control>
```
