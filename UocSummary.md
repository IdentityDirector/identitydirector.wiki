
__Properties__

- FilteredAttributes (This is an optional, string-type property, by default all attributes are shown in the summary.This defines a list of attribute types not to be shown in the summary. The string is in the format of AttributeTypeA, AttributeTypeB, where each resource type is separated by a comma ',')
__Sample Section__
```
<my:Control my:Name="summaryControl" my:TypeName="UocHtmlSummary">
    <my:Properties>
        <my:Property my:Name="FilteredAttributes" my:Value="Class"/>
    </my:Properties>
</my:Control>
```