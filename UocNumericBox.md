This is a simple text box that takes integer values

__Properties__

- MinValue (The minimum value which is possible)
- MaxValue (The maximum value which is possible)
- Value (Numeric Box specific, when specified it's replacing standard Source and Target properties)
__Sample Section__

```
<my:Control my:Name="SampleNumericBox" my:TypeName="UocNumericBox" my:Caption="This is a sample numeric box">
    <my:Properties>
        <my:Property my:Name="MinValue" my:Value="1"/>
        <my:Property my:Name="MaxValue" my:Value="100"/>
        <my:Property my:Name="DefaultValue" my:Value="1"/>
        <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=MailboxQuota}"/>
        <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=MailboxQuota}"/>
    </my:Properties>
</my:Control>
```
