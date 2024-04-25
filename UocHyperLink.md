This is a simple hyperlink control. You can use this control to display information as a hyperlink.

__Properties__

- Text (This is an optional, string-type property. You use this property to define the text that appears as the hyperlink.)
- NavigateUrl(This is an optional, string-type property. You use this property to define the full-path URL that the hyperlink links to. This is mutually exclusive with__ObjectReference__property (below).)
- ObjectReference (This is an optional, reference-type property. If a valid resource is referenced by the GUID that is defined in this property, the hyperlink provides the end user a way to access the resource. This is mutually exclusive with the__NavigateUrl__property (above).)

__Sample Section__


```
<my:Control my:Name="SampleHyperlink" my:TypeName="UocHyperLink" my:Caption="My Hyperlink">
    <my:Properties>
        <my:Property my:Name="Text" my:Value="Go To Microsoft"/>
        <my:Property my:Name="NavigateUrl" my:Value="http://www.microsoft.com/"/>
    </my:Properties>
</my:Control>

<my:Control my:Name="SampleHyperlink" my:TypeName="UocHyperLink" my:Caption="My Hyperlink">
    <my:Properties>
        <my:Property my:Name="ObjectReference" my:Value="{Binding Source=object, Path=Creator}"/>
        <my:Property my:Name="Text" my:Value="{Binding Source=object, Path=Creator/DisplayName}"/>
    </my:Properties>
</my:Control>
```
