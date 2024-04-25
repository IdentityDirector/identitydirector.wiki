This control can be used to open attribute references or when navigating to other view types
__Properties__

- LinkedObject (Used as base resource for following view types: Object Site, Timeline Site, Tree Site, Wizard)
- ActionBarResources (All Action Bar Resources with this Usage Keywords are displayed, multiple keywords should be seperated with ',')
__Sample Section__
```
<my:Control my:Name="ActionBar" my:TypeName="UocActionBar" my:Caption="My Action Bar" my:Description="Displays all Action Bar Resources with UsageKeyword MyActionBar">
    <my:Properties>
        <my:Property my:Name="LinkedObject" my:Value="{Binding Source=object, Path=ObjectID}"/>
        <my:Property my:Name="ActionBarResources" my:Value="MyActionBar"/>
    </my:Properties>
</my:Control>
```
