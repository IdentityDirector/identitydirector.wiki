This control contains a hyperlink. When the hyperlink is clicked, a__Windows Save File__page appears. The user can save the file to their local drive.

__Properties__

- Value (File Download specific, when specified it's replacing standard Source and Target properties)
- Text (This is an optional, string-type attribute that defines the hyperlink text. The user can specify an explicit string for this property.)
- PromptedFileName (This is an optional, string-type attribute. This is the file name that is suggested to the user when they save the downloaded file.)
__Sample Section__

```
<my:Control my:Name="SampleFileDownload" my:TypeName="UocFileDownload" my:Caption="{​​​Binding Source=schema, Path=ConfigurationData.DisplayName, Mode=OneWay}​​​" my:Description="{​​​Binding Source=schema, Path=ConfigurationData.Description, Mode=OneWay}​​​" my:RightsLevel="{​​​Binding Source=rights, Path=ConfigurationData}​​​">
    <my:Properties>
        <my:Property my:Name="Text" my:Value="Download Dummy xml"/>
        <my:Property my:Name="PromptedFileName" my:Value="DummyXML.xml"/>
        <my:Property my:Name="Value" my:Value="{​​​Binding Source=object, Path=ConfigurationData}​​​"/>
    </my:Properties>
</my:Control>
```
