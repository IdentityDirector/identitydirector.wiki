multiselect checkbox (similar to old actiontype in mpr), configuration same as dropdown

__Sample Section__

```
<my:Control my:Name="ActionType" my:TypeName="UocMultiSelect" my:Caption="{Binding Source=schema, Path=ActionType.DisplayName}" my:Description="{Binding Source=schema, Path=ActionType.Description}" my:RightsLevel="{Binding Source=rights, Path=ActionType}">
    <my:Options>
        <my:Option my:Value="Create" my:Caption="%SYMBOL_ActionCreate_END%" my:Hint="%SYMBOL_ActionCreateHint_END%"/>
        <my:Option my:Value="Read" my:Caption="%SYMBOL_ActionRead_END%" my:Hint="%SYMBOL_ActionReadHint_END%"/>
        <my:Option my:Value="Delete" my:Caption="%SYMBOL_ActionDelete_END%" my:Hint="%SYMBOL_ActionDeleteHint_END%"/>
        <my:Option my:Value="Modify" my:Caption="%SYMBOL_ActionModify_END%" my:Hint="%SYMBOL_ActionModifyHint_END%"/>
        <my:Option my:Value="Add" my:Caption="%SYMBOL_ActionAdd_END%" my:Hint="%SYMBOL_ActionAddHint_END%"/>
        <my:Option my:Value="Remove" my:Caption="%SYMBOL_ActionRemove_END%" my:Hint="%SYMBOL_ActionRemoveHint_END%"/>
    </my:Options>
    <my:Properties>
        <my:Property my:Name="ValuePath" my:Value="Value"/>
        <my:Property my:Name="CaptionPath" my:Value="Caption"/>
        <my:Property my:Name="HintPath" my:Value="Hint"/>
        <my:Property my:Name="SelectedValue" my:Value="{Binding Source=object, Path=ActionType}"/>
    </my:Properties>
</my:Control>
```
