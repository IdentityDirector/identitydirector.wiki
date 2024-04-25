__Properties__

- DataType (This is a required, string-type attribute. You can specify this as a__String__,__Integer__, or__DateTime__type explicitly.A Multivalued Reference type should be handled by__UOCListView__or__UOCIdentityPicker__. Multivalued Boolean is not a supported data type.)
- PreviewCount (This number of resources get displayed, the rest get summarized 'and 5 more', when you click on the summary, a dialog opens with all the items)
- Text (Multi Value Control specific, when specified it's replacing standard Source and Target properties)
- RegularExpression (Any regex expression)
- RegularExpressionErrorMessage (Displayed if value is not formatted according to the RegularExpression)
__Sample Section__

```
<my:Control my:Name="SampleMultivalueControl" my:TypeName="UocCommonMultiValueControl"            my:Caption="{​​​​​​Binding Source=schema, Path=UsageKeyword.DisplayName, Mode=OneWay}​​​​​​" my:Description="{​​​​​​Binding Source=schema, Path=UsageKeyword.Description, Mode=OneWay}​​​​​​" my:RightsLevel="{​​​​​​Binding Source=rights, Path=UsageKeyword}​​​​​​">
    <my:Properties>
        <my:Property my:Name="Required" my:Value="{​​​​​​Binding Source=schema, Path=UsageKeyword.Required}​​​​​​"/>
        <my:Property my:Name="DataType" my:Value="String"/>
        <my:Property my:Name="Source" my:Value="{​​​​​​Binding Source=object, Path=UsageKeyword, Mode=TwoWay}​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​Binding Source=object, Path=UsageKeyword, Mode=TwoWay}​​​​​​"/>
    </my:Properties>
</my:Control>
```