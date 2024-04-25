This is a simple control without UI to transfer values or save values in the background.
__Properties__

- Standard properties (Source, Target, DefaultValue)
- ForceTargetUpdateOnVisible
Default is false, if set to true the control will refresh the target value when it's Visible state changes from false to true.
__Sample Section__

```
<my:Control my:Name="SampleDataControl" my:TypeName="UocData">
    <my:Properties>
        <my:Property my:Name="Source" my:Value="Value or Binding which is stored in the background when saving the resource"/>
        <my:Property my:Name="Target" my:Value="{​​​Binding Source=object, Path=Description}​​​​​​​​​​"/>
    </my:Properties>
</my:Control>

Sample with condition:
<my:Control my:Name="InvisibleDisplayNameControl" my:TypeName="UocData" my:Visible="%EXP_{​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=Class}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​=='User'_END%" >
    <my:Properties>
        <my:Property my:Name="Source" my:Value="NewDisplayName" />
        <my:Property my:Name="Target" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​" />
    </my:Properties>
</my:Control>
```