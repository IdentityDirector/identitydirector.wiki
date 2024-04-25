This control contains a text box that displays the location of the local file to be uploaded, a browse file button, and an upload button. When the end user clicks a__Browse__button, a__Windows Open File__window appears. The end user can select one file on their local drive to upload. When the file is selected, the file’s name is shown in the text box.

__Properties__

- Value (File Upload specific, when specified it's replacing standard Source and Target properties)
- ContentType (This is an optional, string-type attribute. This is the data type that the file is saved to on the server. This can be set to__Text__or__Binary__. When the property is missing, the default value is__Binary__.)
- MaxFileSize (This is an optional, string-type attribute.__MaxFileSize__defines how big the uploaded file size can be. By default, if the property is missing, the maximum size is 1  megabyte (MB).) Specifiy the Value in the following format 1 MB: "1"
- PromptedForNoValue (This is an optional, string-type attribute. It defines the text that appears to the user when a file is not being uploaded.)
- AlternateText (This is an optional, string-type property. This property appears as alternative text when the picture cannot be displayed.)
- ImageUrl (Enter the URL of the target picture,http://www.sample.com/picture.png,https://www.sample.com/picture.jpeg, if only file name the file gets loaded from /layoutAssets folder)
- PromptedFileName (This is an optional, string-type attribute. This is the file name that is suggested to the user when they save the downloaded file.)
- AllowedFileTypes (You can specify filetypes: *.gif; *.jpg; *.jpeg; *.png; *.bmp; *.tif; *.tiff)
__Sample Section__

```
<my:Control my:Name="FileUpload" my:TypeName="UocFileUpload" my:Caption="{​​Binding Source=schema, Path=Photo.DisplayName}​​​​​​​​​" my:Description=""  my:RightsLevel="{​​​​​​​​​Binding Source=rights, Path=Photo}​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="MaxHeight" my:Value="100"/>
        <my:Property my:Name="MaxWidth" my:Value="100"/>
        <my:Property my:Name="Required" my:Value="{​​​​​​​​​Binding Source=schema, Path=Photo.Required}​​​​​​​​​"/>
        <my:Property my:Name="ContentType" my:Value="Image"/>
        <my:Property my:Name="AllowedFileTypes" my:Value="*.gif; *.jpg; *.jpeg; *.png; *.bmp; *.tif; *.tiff"/>
        <my:Property my:Name="ImageUrl" my:Value="user/ic_person.png"/>
        <my:Property my:Name="Value" my:Value="{​​​​​​​​​Binding Source=object, Path=Photo, Mode=TwoWay}​​​​​​​​​"/>
        <my:Property my:Name="PromptForNoValue" my:Value="%SYMBOL_PhotoPromptForNoValueCaption_END%"/>
        <my:Property my:Name="AlternateText" my:Value="{​​​​​​​​​Binding Source=schema, Path=Photo.DisplayName}​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```