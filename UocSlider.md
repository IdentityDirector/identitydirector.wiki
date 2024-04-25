
This control is used to display a slider for any kind of numeric values

__Properties__

- MinValue (The minimum value which is possible)
- MaxValue (The maximum value which is possible)
- StepSize (The stepsize which the slider is using)
- Postfix (A string-type value which is appended to the number in the UI)
__Sample Section__

```
<my:Control my:Name="SampleSlider" my:TypeName="UocSlider" my:Caption="This is a sample slider">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="{​​​​​​Binding Source=object, Path=MailboxQuota}​​​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​Binding Source=object, Path=MailboxQuota}​​​​​​"/>
        <my:Property my:Name="MinValue" my:Value="30"/>
        <my:Property my:Name="MaxValue" my:Value="3000"/>
        <my:Property my:Name="StepSize" my:Value="10"/>
        <my:Property my:Name="Postfix" my:Value="MB"/>
    </my:Properties>
</my:Control>
```

