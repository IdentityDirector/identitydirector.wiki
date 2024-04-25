
The Grouping element defines the overall layout of a panel. It acts as a container that groups together individual controls into different sections and tabs. The following is the XSD schema for the Grouping element:

```
<xsd:element name="Grouping">
     <xsd:complexType>
          <xsd:sequence>
               <xsd:element ref="my:Control" minOccurs="1" maxOccurs="*"/>
          </xsd:sequence>
          <xsd:attribute ref="my:Name"/>
          <xsd:attribute ref="my:Caption"/>
          <xsd:attribute ref="my:Description"/>
          <xsd:attribute ref="my:Enabled"/>
          <xsd:attribute ref="my:Visible"/>
          <xsd:attribute ref="my:IsHeader"/>
          <xsd:attribute ref="my:IsSummary"/>
     </xsd:complexType>
</xsd:element>
```
There are three types of Groupings:

1. __Header Grouping__: A Header Grouping is optional. There can only be one Header Grouping in a Panel. A Header Grouping appears on top of a panel as caption.  Only one UocCaptionControl is allowed to be used in this grouping. For an example of a Header Grouping see the Sample section.
1. __Content Groupings__: At least one Content Grouping is required. There can be multiple Content Groupings in a Panel. A Content Grouping appears as the main content of an Dialog Configuration page. Each Content Grouping appears as a tab in the same Panel and can hold an unlimited amount of controls. See the Sample section below for an example of a Content Grouping.
1. __Summary Grouping__: A Summary Grouping is optional. There can only be one Summary Grouping in a Panel. The Summary Grouping appears as a confirmation dialog, where all changes are listed after finishing the dialog.

## Attributes
* Caption: The Caption appears as the header caption in a Header Grouping. It appears as the tab caption of a content grouping.
* Enabled: An optional Boolean attribute, Enabled is set to true when it is missing. If Enabled is set to false, the end user sees a Disabled tab. This attribute is functional only in a Content grouping.Not working in Wizard Mode.
* Visible: You can hide an RCDC page tab by setting this attribute to false. By default, this optional, Boolean-type attribute is set to true. This attribute is functional only in a Content Grouping and in a Summary Grouping.
* IsHeader: This attribute is an optional, Boolean attribute that defines whether the Grouping is a Header Grouping. If this attribute is not specified, it is set to false.
* IsSummary: This is an optional, Boolean attribute that defines whether the Grouping is a Summary Grouping. If this attribute is not specified it is set to false.
* Description: Not Used.
* Name: Not used.

### Content Grouping

```
<my:Grouping my:Caption="Content Grouping">
    ...
</my:Grouping>
```
![img-9-bd69cb84a0cc4fdd88d30ec2d7f6cfbf](https://github.com/manuelkirsch/identitydirector/assets/14841731/926b703c-86c5-4039-ab72-289a52372bbe)



### Summary Grouping

```
<my:Grouping my:IsSummary="true">
</my:Grouping>
```

### Header Grouping

```
<my:Grouping my:IsHeader="true">
   <my:Control my:Description="{​​Binding Source=object, Path=DisplayName}​​​​​​​​​">
   </my:Control>
</my:Grouping>
```