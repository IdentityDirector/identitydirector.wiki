The Panel is the core element in an layout. It supports unlimited groupings (tabs). Performance is decreasing when using more than 20 groupings. All attributes of the Panel are ignored. The following is the XSD schema for the Panel element:
```
<xsd:element name="Panel">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="my:Grouping" minOccurs="1" maxOccurs="*"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:element>
```