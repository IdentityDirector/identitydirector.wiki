__Properties__

- Checked (Checkbox specific, when specified it's replacing standard Source and Target properties)
- Filter
- ItemSource
    - Option 1: Custom Binding
        - {​​​​​​Binding Source=filter Path=ObjectTypeDescription}​​​​​​ (Displays all Objects from the specified ObjectType in the Path field, Attributes can be modified in Value, Hint, Caption Properties)

    - Option 2: MV Attribute
        -


Selected Value required

Filter UocDropDownList:
```
<my:Control my:Name="SelectedAttribute" my:TypeName="UocDropDownList" my:Caption="{​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=SelectedAttribute.DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:Description="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=SelectedAttribute.Description}​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=SelectedAttribute}​​​​​​​​​​​​​​​​​​​​​​​​​​​">
        <my:Properties>
          <my:Property my:Name="Filter" my:Value="/AttributeTypeDescription"/>
          <my:Property my:Name="CaptionPath" my:Value="DisplayName"/>
          <my:Property my:Name="ValuePath" my:Value="ObjectID"/>
          <my:Property my:Name="HintPath" my:Value="Description"/>
          <my:Property my:Name="SelectedValue" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=SelectedAttribute, Mode=TwoWay}​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
        </my:Properties>
      </my:Control>
```
Cascaded:
```
<my:Control my:Name="BdokGroup" my:TypeName="UocIdentityPicker" my:Caption="{​​​​​​​​Binding Source=schema, Path=BdokGroup.DisplayName}​​​​​​​​" my:Description="">
                <my:Properties>
                    <my:Property my:Name="Required" my:Value="true"/>
                    <my:Property my:Name="Mode" my:Value="SingleResult"/>
                    <my:Property my:Name="ObjectTypes" my:Value="BdokGroup"/>
                    <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName"/>
                    <my:Property my:Name="AttributesToSearch" my:Value="DisplayName"/>
                    <my:Property my:Name="UsageKeywords" my:Value="BdokGroup"/>
                    <my:Property my:Name="ResultObjectType" my:Value="BdokGroup"/>
                    <my:Property my:Name="Value" my:Value="{​​​​​​​​Binding Source=object, Path=BdokGroup, Mode=TwoWay}​​​​​​​​"/>
                </my:Properties>
            </my:Control>
            <my:Control my:Name="Service" my:TypeName="UocDropDownList" my:Caption="{​​​​​​​​Binding Source=schema, Path=Service.DisplayName}​​​​​​​​" my:Description="{​​​​​​​​Binding Source=schema, Path=Service.Description}​​​​​​​​" my:RightsLevel="{​​​​​​​​Binding Source=rights, Path=Service}​​​​​​​​" my:Visible="%EXP_{​​​​​​​​Binding Source=object, Path=BdokGroup/Services, Mode=TwoWay}​​​​​​​​!=''_END%">
                <my:Properties>
                    <my:Property my:Name="Required" my:Value="true"/>
                    <my:Property my:Name="ItemSource" my:Value="{​​​​​​​​Binding Source=object, Path=BdokGroup/Services, Mode=TwoWay}​​​​​​​​"/>
                    <my:Property my:Name="CaptionPath" my:Value="DisplayName"/>
                    <my:Property my:Name="ValuePath" my:Value="ObjectID"/>
                    <my:Property my:Name="HintPath" my:Value="Code"/>
                    <my:Property my:Name="SelectedValue" my:Value="{​​​​​​​​Binding Source=object, Path=Service, Mode=TwoWay}​​​​​​​​"/>
                </my:Properties>
            </my:Control>
```

Option UocDropDownList:
```
<my:Control my:Name="MembershipType" my:TypeName="UocDropDownList" my:Caption="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=MembershipType.DisplayName}​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:Description="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=MembershipType.Description}​​​​​​​​​​​​​​​​​​​​​​​​​​​" my:RightsLevel="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=MembershipType}​​​​​​​​​​​​​​​​​​​​​​​​​​​">
                <my:Options>
                    <my:Option my:Value="Static" my:Caption="Static" my:Hint="Static"/>
                    <my:Option my:Value="Manager" my:Caption="Manager" my:Hint="Manager"/>
                </my:Options>
                <my:Properties>
                    <my:Property my:Name="Required" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=MembershipType.Required}​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
                    <my:Property my:Name="SelectedValue" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=MembershipType, Mode=TwoWay}​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
                </my:Properties>
            </my:Control>
```