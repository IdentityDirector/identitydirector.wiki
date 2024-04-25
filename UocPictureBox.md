This control is used to render picture, binary-type data. The picture can be rendered either by a provided image URL, binary-type data, an image file from /layoutAssets folder, or the attribute source that contains picture-type data.
__Properties__

- MaxHeight (This is an optional, string type-property. It defines the maximum height of the image to be rendered in pixels.)
- MaxWidth (This is an optional, string-type property. It defines the maximum width of the image to be rendered in pixels.)
- ImageData (This is a binary-type property. Use this property to bind a data source with the displayed image. The bound data source has to be of binary. You can also use this field to explicitly set a picture by providing data in byte[] format.)
- ImageResource (This is an optional, binary-type property.)
- ImageUrl (Enter the URL of the target picture,http://www.sample.com/picture.png,https://www.sample.com/picture.jpeg, if only file name the file gets loaded from /layoutAssets folder)
- AlternativeText/AlternateText (This is an optional, string-type property. This property appears as alternative text when the picture cannot be displayed.)
__Sample Section__

```
<my:Control my:Name="SamplePictureBox" my:TypeName="UocPictureBox" my:RightsLevel="{Binding Source=rights, Path=Photo}">
    <my:Properties>
        <my:Property my:Name="MaxHeight" my:Value="100" />
        <my:Property my:Name="MaxWidth" my:Value="100" />
        <my:Property my:Name="ImageData" my:Value="{Binding Source=object, Path=Photo}" />
    </my:Properties>
</my:Control>
```


