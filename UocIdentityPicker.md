This control is used to find and select other objects in the system and save them as references.

It consists of an optional **Browse** dialog and an intelligent resolve box. The **Resolve** box consists of an text box to enter the object name, all objects found will then appear in an dropdown area, and a **Browse** button to prompt a pop-up Browsedialog. The Browse window makes it possible for the user to select objects through a list-view control. The selected identity from the Browse window is reflected in the Resolve box.

## Properties
- Default Properties

Name|Description|
----|-----------|
Value||
UsageKeywords||
Filter||
ResultObjectType||
Mode|Required when using Multivalue attributes|
AttributesToSearch||
ColumnsToDisplay||
Rows||
MainSearchScreenText||
AllowedSelection||
AllowedSelectionErrorMessage||
ShowButton||
AutocompleteFilter||
ListViewAddTitle||
PreviewObjectCount||

## Sample Section Single Value

```
<my:Control my:Name="SingleSelectionIdentityPicker" my:TypeName="UocIdentityPicker" my:Caption="A Single Selection Identity Picker" my:Description="The user is allowed to select only one entry here." my:RightsLevel="{​Binding Source=rights, Path=Manager}​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Required" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=Manager.Required}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
        <my:Property my:Name="Mode" my:Value="SingleResult" />
        <!--Columns displayed in list view in pop-up window-->
        <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName, ObjectType" />
        <!--Identities will be resolved against following attribute in the resolve textbox when resolve button is clicked.-->
        <my:Property my:Name="AttributesToSearch" my:Value="DisplayName, AccountName" />
        <!--single valued reference type attribute is used to bind the control-->
        <my:Property my:Name="Value" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=Manager , Mode=TwoWay}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​" />
        <!--Scoping the list explicitly to All Persons name contains letter "e"-->
        <my:Property my:Name="Filter" my:Value="/Person[contains(JobTitle, 'Manager')]"/>
        <!--Result object type specify the type is Person-->
        <my:Property my:Name="ResultObjectType" my:Value="Person"/>
        <my:Property my:Name="ListViewTitle" my:Value="Select only one entry" />
        <my:Property my:Name="PreviewTitle" my:Value="Entry selected:" />
    </my:Properties>
</my:Control>
```
## Sample Section Multi Value

```
<my:Control my:Name="multiSelectionIdentityPicker" my:TypeName="UocIdentityPicker" my:Caption="A multi Selection Identity Picker" my:Description="The user is allowed to select more than one entry here" my:RightsLevel="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=rights, Path=ExplicitMember}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​">
    <my:Properties>
        <my:Property my:Name="Required" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=schema, Path=ExplicitMember.Required}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​"/>
        <my:Property my:Name="Mode" my:Value="MultipleResult" />
        <my:Property my:Name="Rows" my:Value="10" />
        <!--There are existing search scopes that has key word "Person" and "Group" use both sets of search scopes here.-->
        <my:Property my:Name="UsageKeywords" my:Value="Person,Group"/>
        <!--Columns displayed in list view in pop-up window-->
        <my:Property my:Name="ColumnsToDisplay" my:Value="DisplayName, ObjectType" />
        <!--Identities will be resolved against following attribute in the resolve textbox when resolve button is clicked.-->
        <my:Property my:Name="AttributesToSearch" my:Value="DisplayName, AccountName" />
        <!--multi valued reference type attribute is used to bind the control-->
        <my:Property my:Name="Value" my:Value="{​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding Source=object, Path=ExplicitMember , Mode=TwoWay}​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​" />
        <my:Property my:Name="ResultObjectType" my:Value="Resource"/>
        <my:Property my:Name="ListViewTitle" my:Value="Select multiple entries" />
        <my:Property my:Name="PreviewTitle" my:Value="Entries selected" />
    </my:Properties>
</my:Control>
```

### No Display Name Object

If the referenced Object is shown as ⟨ No Display Name ⟩ the current user either has no rights to read the object or the displayname of the object. 
Minimum permissions required to see the referenced objects displayname are **Read** permissions for following attributes of the referenced object: ObjectType, ObjectID, DisplayName.

<img width="317" alt="img-43-ef36dca3ffe040b29ec4d90054dbad30" src="https://github.com/manuelkirsch/identitydirector/assets/14841731/2164b4c6-a74b-462a-af5c-18da3f61db5d">

