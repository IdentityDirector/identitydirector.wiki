All Bindings are automatically two way bindings.
{​​Binding Source=x, Path=y}​​​​​​​​​


| Type | Source | Path |
| --- | --- | --- |
| Current Object | object | [AttributeName] |
| Schema | schema | [AttributeName].DisplayName<br />[AttributeName].Description<br />[AttributeName].StringRegex<br />[AttributeName].IntegerValueMinimum<br />[AttributeName].IntegerValueMaximum<br />[AttributeName].LocalizedAllowedValues<br /> |
| Rights | rights | [AttributeName] |
| Current User | user | [AttributeName] |
| Reference Attributes | object | [AttributeName/AttributeName] e.g. DisplayName of Manager (Read Only)<br /> |
| Locale Selection | schemaLocConfig | SupportedLanguageCode |
| Localized Values | localization | [AttributeName]<br /> |
| Sync Rule Data Source (MV Data Object) | syncruledatasource | [AttributeName] |