This is a datepicker, it can work as date, time or datetime control.

__Properties__

- DateTimeFormat (DateTime, DateOnly, TimeOnly) (If using %Today%, use DateOnly)
    - TimeOnly does set Date to 01.01.1970 if it is an DateTime attribute, if it is an String attribute it saves the time in the format hh:mm

- Value (DateTimeControl specific, when specified it's replacing standard Source and Target properties)
__Sample Section__

```
<my:Control my:Name="SampleDateTime" my:TypeName="UocDateTimeControl" my:Caption="Sample Date Time Control" my:Description="This is a datetime sample">
    <my:Properties>
        <my:Property my:Name="DateTimeFormat" my:Value="DateTime"/>
        <my:Property my:Name="Source" my:Value="{​​​​Binding Source=object, Path=EmployeeEndDate}​​​​"/>
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​​​​​​​​​Binding Source=object, Path=EmployeeEndDate}​​​​​​​​​​​​​​​​​​"/>
    </my:Properties>
</my:Control>
```