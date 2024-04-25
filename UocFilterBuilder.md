This is a simple control to create XPath filters with a graphical user interface. It supports most of the XPath Syntax. If used in Sets or Groups the Filter has to be wrapped in the appropriate XML enclosure to work in the FIMService, this can be done by using the %FILTER_{​​​​Binding Source=object, Path=Filter}​​​​_END% expression.
__Properties__

- Standard properties (Source, Target, DefaultValue)
- PermittedObjectTypes
This is an optional, string-type property, by default all resource types are available.This defines a list of resource types to be shown in the select statement of a filter builder. The string is in the format of ResourceTypeA, ResourceTypeB, where each resource type is separated by a comma ','.
- PermittedAttributeTypes
This is an optional, string-type property, by default all attribute types are available.This defines a list of attribute types to be shown in the select statement of a filter builder. The string is in the format of AttributeA, AttributeB, where each resource type is separated by a comma ','.
- AllEligibleResourcesFilterOption
This is an optional, boolean-type property, by default it is set to false. If set to true the filterbuilder will show the option "All eligible resources" and automatically select the filter to only include object from ObjectType 'Person' and 'Group' without showing this in the filterbuilder UI. Therefore it is possible to still define nested filters in addition to this automatic ObjectType selection. If the group is created with such an filter it will shop up in the Filterbuilder even when this option is set to false.
__Sample Section__

```
<my:Control my:Name="SampleFilterBuilder" my:TypeName="UocFilterBuilder" my:Caption="{​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=Filter.DisplayName}​​​​​​​​​​​​​​​​​​" my:Description="{​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=Filter.Description}​​​​​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=object, Path=Filter}​​​​​​​​​​​​​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=object, Path=Filter}​​​​​​​​​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```

