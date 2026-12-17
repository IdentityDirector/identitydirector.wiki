# Control Properties Matrix

This comprehensive matrix documents all properties available for each control type in Identity Director. Properties are categorized by inheritance and usage patterns.

## Property Categories

### 🔵 Common Properties
Properties available on all controls through base inheritance.

### 🟢 Data Binding Properties  
Properties for connecting controls to data sources.

### 🟡 Validation Properties
Properties for input validation and constraints.

### 🔴 Display Properties
Properties affecting visual presentation.

### 🟣 Behavior Properties
Control-specific functional properties.

## Universal Properties (All Controls)

| Property | Type | Category | Default | Description | Example |
|----------|------|----------|---------|-------------|---------|
| **Enabled** | Boolean/Expression | 🔵 Common | true | Enable/disable control | `my:Value="true"` |
| **Visible** | Boolean/Expression | 🔵 Common | true | Show/hide control | `my:Value="%EXP_{Binding} == 'Active'_END%"` |
| **ReadOnly** | Boolean | 🔵 Common | false | Make control read-only | `my:Value="true"` |
| **Required** | Boolean | 🟡 Validation | false | Mark field as mandatory | `my:Value="true"` |
| **Source** | Binding | 🟢 Data | - | Data source binding | `my:Value="{Binding Source=object, Path=Email}"` |
| **Target** | Binding | 🟢 Data | - | Data target for updates | `my:Value="{Binding Source=object, Path=Email}"` |
| **DefaultValue** | String/Variable | 🟢 Data | - | Initial value if source is null | `my:Value="%LoginID%"` |

## Control-Specific Properties

### UocTextBox

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Text** | Binding | 🟢 Data | - | No* | Combined Source/Target |
| **RegularExpression** | String | 🟡 Validation | - | No | Validation regex pattern |
| **RegularExpressionErrorMessage** | String | 🟡 Validation | - | No** | Error for regex failure |
| **MaxLength** | Integer | 🟡 Validation | - | No | Maximum characters |
| **Rows** | Integer | 🔴 Display | 1 | No | Number of rows (>1 for textarea) |
| **UniquenessValidationXPath** | String | 🟡 Validation | - | No | XPath for uniqueness check |
| **UniquenessErrorMessage** | String | 🟡 Validation | - | No** | Error for non-unique value |

*Either Text OR Source/Target required
**Required if validation property is set

### UocNumericBox

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Integer attribute binding |
| **Target** | Binding | 🟢 Data | - | Yes | Integer attribute binding |
| **MinValue** | Integer | 🟡 Validation | - | No | Minimum allowed value |
| **MaxValue** | Integer | 🟡 Validation | - | No | Maximum allowed value |
| **Postfix** | String | 🔴 Display | - | No | Text appended after value (e.g., "GB") |

### UocCheckBox

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Boolean attribute binding |
| **Target** | Binding | 🟢 Data | - | Yes | Boolean attribute binding |
| **CheckedValue** | String | 🟣 Behavior | true | No | Value when checked |
| **UncheckedValue** | String | 🟣 Behavior | false | No | Value when unchecked |

### UocDateTimeControl

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | DateTime attribute binding |
| **Target** | Binding | 🟢 Data | - | Yes | DateTime attribute binding |
| **DateTimeFormat** | String | 🔴 Display | DateTime | No | "Date", "Time", or "DateTime" |
| **MinValue** | Date/Variable | 🟡 Validation | - | No | Minimum date (e.g., %Today%) |
| **MaxValue** | Date/Variable | 🟡 Validation | - | No | Maximum date (e.g., %FromToday_365%) |

### UocDropDownList

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Selected value binding |
| **Target** | Binding | 🟢 Data | - | Yes | Selected value binding |
| **ItemSource** | Binding/Expression | 🟢 Data | - | No* | Dynamic options source |
| **ValuePath** | String | 🟢 Data | - | No** | Path to option value |
| **CaptionPath** | String | 🔴 Display | - | No** | Path to option caption |
| **SelectedValue** | String/Binding | 🟢 Data | - | No | Default selection |
| **EmptyValue** | String | 🟣 Behavior | - | No | Value for empty selection |

*Required if not using static Options
**Required if using ItemSource

### UocMultiSelect

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Multi-value binding |
| **Target** | Binding | 🟢 Data | - | Yes | Multi-value binding |
| **ItemSource** | Binding | 🟢 Data | - | No* | Dynamic options |
| **ValuePath** | String | 🟢 Data | - | No** | Option value path |
| **CaptionPath** | String | 🔴 Display | - | No** | Option caption path |
| **Size** | Integer | 🔴 Display | 6 | No | Visible rows |

### UocRadioButtonList

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Selected value |
| **Target** | Binding | 🟢 Data | - | Yes | Selected value |
| **ItemSource** | Binding | 🟢 Data | - | No* | Dynamic options |
| **ValuePath** | String | 🟢 Data | - | No** | Option value path |
| **CaptionPath** | String | 🔴 Display | - | No** | Option caption path |
| **Orientation** | String | 🔴 Display | Vertical | No | "Vertical" or "Horizontal" |

### UocIdentityPicker

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Reference attribute |
| **Target** | Binding | 🟢 Data | - | Yes | Reference attribute |
| **Mode** | String | 🟣 Behavior | SingleResult | No | "SingleResult" or "MultipleResult" |
| **UsageKeywords** | String | 🟣 Behavior | - | No | Resource types (e.g., "Person") |
| **Filter** | String/Expression | 🟣 Behavior | - | No | XPath filter |
| **AttributesToSearch** | String | 🟣 Behavior | DisplayName | No | Searchable attributes (semicolon-separated) |
| **ColumnsToDisplay** | String | 🔴 Display | DisplayName | No | Display columns (semicolon-separated) |
| **ResultObjectType** | String | 🟣 Behavior | - | No | Expected object type |
| **ListViewTitle** | String | 🔴 Display | - | No | Picker dialog title |
| **SearchOnLoad** | Boolean | 🟣 Behavior | false | No | Auto-search on open |
| **PreviewTitle** | String | 🔴 Display | - | No | Preview pane title |
| **MainSearchScreenText** | String | 🔴 Display | - | No | Search instructions |

### UocListView

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **ListFilter** | String/Expression | 🟣 Behavior | - | Yes* | XPath filter |
| **TargetAttribute** | String | 🟢 Data | - | No** | Attribute to display |
| **ItemClickBehavior** | String | 🟣 Behavior | ModelessDialog | No | "ModelessDialog", "ModalDialog", "None" |
| **EmptyResultText** | String | 🔴 Display | - | No | No results message |
| **PageSize** | Integer | 🔴 Display | 100 | No | Items per page |
| **ShowPaginator** | Boolean/Expression | 🔴 Display | true | No | Show list footer with paginator; if false, only the first PageSize rows can be seen |
| **ShowTitleBar** | Boolean | 🔴 Display | true | No | Show title bar |
| **ShowActionBar** | Boolean | 🔴 Display | false | No | Show actions |
| **ShowPreview** | Boolean | 🔴 Display | false | No | Show preview pane |
| **ShowSearchControl** | Boolean | 🔴 Display | false | No | Show search box |
| **EnableSelection** | Boolean | 🟣 Behavior | false | No | Allow selection |
| **SingleSelection** | Boolean | 🟣 Behavior | true | No | Single vs multi-select |
| **RedirectUrl** | String | 🟣 Behavior | - | No | Navigation URL |
| **RefreshInterval** | Integer | 🟣 Behavior | - | No | Auto-refresh (seconds) |

*Either ListFilter or TargetAttribute required

### UocSlider

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Numeric binding |
| **Target** | Binding | 🟢 Data | - | Yes | Numeric binding |
| **MinValue** | Integer | 🟡 Validation | 0 | No | Minimum value |
| **MaxValue** | Integer | 🟡 Validation | 100 | No | Maximum value |
| **StepSize** | Integer | 🟣 Behavior | 1 | No | Step increment |
| **Postfix** | String | 🔴 Display | - | No | Text appended to value (e.g., "MB", "%") |

### UocLabel

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Text** | String/Binding | 🔴 Display | - | No* | Display text |
| **Source** | Binding | 🟢 Data | - | No* | Data source for display value |
| **TextStyleBold** | Boolean | 🔴 Display | false | No | Display text in bold |
| **TextStyleItalic** | Boolean | 🔴 Display | false | No | Display text in italic |

*Use either Text OR Source

### UocCaptionControl

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Caption text source |
| **CaptionCssClass** | String | 🔴 Display | - | No | CSS class name |

### UocHyperLink

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Text** | String/Binding | 🔴 Display | - | Yes | Link text |
| **NavigateUrl** | String/Binding | 🟣 Behavior | - | Yes | Target URL |
| **Target** | String | 🟣 Behavior | _self | No | Link target (_blank, _self) |

### UocCommonMultiValueControl

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Multi-value attribute |
| **Target** | Binding | 🟢 Data | - | Yes | Multi-value attribute |
| **Columns** | Integer | 🔴 Display | 1 | No | Display columns |
| **ItemValidationExpression** | String | 🟡 Validation | - | No | Per-item validation |

### UocFilterBuilder

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Filter attribute |
| **Target** | Binding | 🟢 Data | - | Yes | Filter attribute |
| **PermittedObjectTypes** | String | 🟣 Behavior | - | No | Allowed types (semicolon-separated) |
| **FilterType** | String | 🟣 Behavior | - | No | Filter template type |

### UocFileUpload

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Binary attribute |
| **Target** | Binding | 🟢 Data | - | Yes | Binary attribute |
| **MaxFileSize** | Integer | 🟡 Validation | - | No | Max size in bytes |
| **AcceptedFileTypes** | String | 🟡 Validation | - | No | MIME types (comma-separated) |

### UocFileDownload

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Binary attribute |
| **DownloadText** | String | 🔴 Display | Download | No | Link text |

### UocColorPicker

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Color value binding |
| **Target** | Binding | 🟢 Data | - | Yes | Color value binding |
| **Format** | String | 🟣 Behavior | hex | No | "hex", "rgb", "hsl" |

### UocIcon

| Property | Type | Category | Default | Required | Description |
|----------|------|----------|---------|----------|-------------|
| **Source** | Binding | 🟢 Data | - | Yes | Icon identifier |
| **Target** | Binding | 🟢 Data | - | Yes | Icon identifier |
| **IconSet** | String | 🟣 Behavior | material | No | Icon library name |

## Property Combinations

### Common Patterns

| Pattern | Properties | Use Case |
|---------|------------|----------|
| **Required with Validation** | Required + RegularExpression + RegularExpressionErrorMessage | Email, phone validation |
| **Date Range** | MinValue + MaxValue + DefaultValue | Contract dates, expiration |
| **Dynamic Options** | ItemSource + ValuePath + CaptionPath | Department lists |
| **Conditional Required** | Required + Visible/Enabled (expression) | Contractor-only fields |
| **Reference with Filter** | Source/Target + Filter + UsageKeywords | Manager selection |

### Invalid Combinations

| Control | Invalid Combination | Reason |
|---------|-------------------|---------|
| UocTextBox | Text + Source/Target | Use either Text OR Source/Target |
| All | RegularExpression without RegularExpressionErrorMessage | Error message required |
| UocDropDownList | ItemSource + static Options | Use one or the other |
| UocIdentityPicker | Mode="MultipleResult" + single-value attribute | Attribute must be multi-valued |

## Property Inheritance Tree

```
AbstractControl (Base)
├── Common Properties (all controls)
│   ├── Enabled
│   ├── Visible
│   ├── ReadOnly
│   └── Required
│
├── Data Binding Properties
│   ├── Source
│   ├── Target
│   └── DefaultValue
│
└── Control-Specific Properties
    ├── Input Controls
    │   ├── UocTextBox (+ Text, RegularExpression, MaxLength)
    │   ├── UocNumericBox (+ MinValue, MaxValue)
    │   ├── UocCheckBox (+ CheckedValue, UncheckedValue)
    │   └── UocDateTimeControl (+ DateTimeFormat, MinValue, MaxValue)
    │
    ├── Selection Controls
    │   ├── UocDropDownList (+ ItemSource, ValuePath, CaptionPath)
    │   ├── UocMultiSelect (+ ItemSource, Size)
    │   └── UocRadioButtonList (+ ItemSource, Orientation)
    │
    └── Reference Controls
        ├── UocIdentityPicker (+ Mode, Filter, UsageKeywords)
        └── UocListView (+ ListFilter, PageSize, ShowPaginator, ShowTitleBar)
```

## Performance Impact

### High Impact Properties
| Property | Control | Impact | Mitigation |
|----------|---------|--------|------------|
| UniquenessValidationXPath | UocTextBox | Server call per keystroke | Debounce validation |
| ListFilter (complex) | UocListView | Heavy query | Use pagination |
| ItemSource (large) | UocDropDownList | Memory usage | Limit results |
| RefreshInterval | UocListView | Continuous polling | Use reasonable intervals |

### Low Impact Properties
| Property | Control | Reason |
|----------|---------|--------|
| Required | All | Client-side only |
| RegularExpression | UocTextBox | Client-side validation |
| Visible/Enabled | All | CSS manipulation only |
| DefaultValue | All | Set once on load |

## Migration Reference

### MIM Portal RCDC → Identity Director

| RCDC Property | Identity Director Property | Notes |
|---------------|---------------------------|-------|
| my:Control/@my:AutoPostback | - | Not needed, auto-handled |
| my:Control/@my:PromptedValue | DefaultValue | Simplified syntax |
| UocTextBox/@my:Columns | - | Removed |
| UocTextBox/@my:Wrap | - | Removed |
| UocListView/@my:IsMultiSelect | EnableSelection + SingleSelection | Split into two properties |
| UocIdentityPicker/@my:Hint | my:Hint (control attribute) | Moved to control level |

## Validation Rules

### Required Combinations
1. **RegularExpression** → requires **RegularExpressionErrorMessage**
2. **UniquenessValidationXPath** → requires **UniquenessErrorMessage**
3. **ItemSource** → requires **ValuePath** and **CaptionPath**
4. **Filter expressions** → require proper escaping of quotes

### Type Matching
1. **Source/Target bindings** must match attribute data type
2. **MinValue/MaxValue** must match control type (Integer for Numeric, Date for DateTime)
3. **DefaultValue** must be compatible with attribute type
4. **Multi-value controls** require multi-value attributes

## Best Practices

### DO ✅
- Use schema bindings for captions
- Set RightsLevel for all data controls
- Provide error messages for all validations
- Use DefaultValue for better UX
- Test property combinations

### DON'T ❌
- Mix Text with Source/Target in UocTextBox
- Forget error messages for validation
- Use complex expressions in frequently evaluated properties
- Hardcode values that should be dynamic
- Ignore performance impact of validation

## Quick Reference

### Most Used Property Combinations

```xml
<!-- Required Text Field with Validation -->
<my:Properties>
  <my:Property my:Name="Required" my:Value="true"/>
  <my:Property my:Name="RegularExpression" my:Value="[pattern]"/>
  <my:Property my:Name="RegularExpressionErrorMessage" my:Value="Invalid format"/>
  <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Attribute}"/>
  <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Attribute}"/>
</my:Properties>

<!-- Dropdown with Dynamic Options -->
<my:Properties>
  <my:Property my:Name="ItemSource" my:Value="{Binding Source=schema, Path=Department.LocalizedAllowedValues}"/>
  <my:Property my:Name="ValuePath" my:Value="Value"/>
  <my:Property my:Name="CaptionPath" my:Value="Caption"/>
  <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Department}"/>
  <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Department}"/>
</my:Properties>

<!-- Date with Range Validation -->
<my:Properties>
  <my:Property my:Name="DateTimeFormat" my:Value="Date"/>
  <my:Property my:Name="MinValue" my:Value="%Today%"/>
  <my:Property my:Name="MaxValue" my:Value="%FromToday_365%"/>
  <my:Property my:Name="DefaultValue" my:Value="%FromToday_30%"/>
  <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ExpirationDate}"/>
  <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ExpirationDate}"/>
</my:Properties>
```

## Next Steps

- [XML Schema Reference](XML-Schema-Reference) - Complete XML structure
- [Advanced Patterns](Advanced-Patterns) - Complex property usage
- Individual control documentation for specific details