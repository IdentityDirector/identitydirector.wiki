UocListView controls do not work in Create Dialog Configurations, because searching objects via XPath Filter does not work because the underlying object is not available in the database.

__Properties__

- ResultObjectType (By default it is the generic Resource object type)
- ActionBarResources (, delimited list of keywords for action bar resources)
- ShowTitleBar
- ListViewTitle
- MainSearchScreenText
- ListViewAddTitle
- ListFilter (Filter used to show result set)
- EnableSelection
- SingleSelection
- PageSize
- Filter (Filter used in manage dialog)
__Optional Properties__

- EmptyResultText (Custom empty result text displayed when result set is empty.)
- ShowRefreshButton (If true the action bar will be displayed including a refresh button which refreshs the lists data.)
__Old properties without function__


- ShowPreview (not required in identity director)
- ShowSearchControl (can be done by specifying defaultFilter in ActionBarResources property)
- ItemClickBehavior (not required in identity director)
- ShowActionBar (action bar is automatically displayed as soos as an action bar configuration is specified in other properties)

```
<my:Control my:Name="RequestList" my:TypeName="UocListView" my:ExpandArea="true" my:Caption="Requests" my:Description="Current Membership Requests" my:RightsLevel="{​​​​​​​Binding Source=rights, Path=DisplayName}​​​​​​​">    <my:Properties>
        <my:Property my:Name="ColumnsToDisplay" my:Value="MembershipRequestRole,MembershipRequestType,MembershipRequestCostcenter,MembershipRequestValidFrom,MembershipRequestValidTo"/>
        <my:Property my:Name="ReadOnly" my:Value="true"/>
        <my:Property my:Name="ListFilter" my:Value="/MembershipRequest[MembershipRequestUser='%ObjectID%']"/>
        <my:Property my:Name="ResultObjectType" my:Value="MembershipRequest"/>
        <my:Property my:Name="PageSize" my:Value="10"/>
        <my:Property my:Name="ShowTitleBar" my:Value="false"/>
        <my:Property my:Name="ShowPreview" my:Value="false"/>
        <my:Property my:Name="ShowSearchControl" my:Value="false"/>
        <my:Property my:Name="SingleSelection" my:Value="true"/>
        <my:Property my:Name="ListViewTitle" my:Value="Requests"/>
        <my:Property my:Name="EnableSelection" my:Value="false"/>
        <my:Property my:Name="ShowActionBar" my:Value="true"/>
        <my:Property my:Name="ActionBarResources" my:Value="RequestActionRCDC"/>
    </my:Properties>
</my:Control>
```

Example when using Multivalue Reference attributes
```
<my:Control my:Name="IndividualGroupList" my:TypeName="UocListView" my:Caption="Individual Groups" my:Description="" my:RightsLevel="{Binding Source=rights, Path=Groups}">
	<my:Properties>
		<my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName,AccountName"/>
		<my:Property my:Name="UsageKeywords" my:Value="RCDCIndividualGroup"/>
		<my:Property my:Name="SelectedValue" my:Value="{Binding Source=object, Path=Groups}"/>
	</my:Properties>
</my:Control>
```