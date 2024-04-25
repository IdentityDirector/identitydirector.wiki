# UI Configuration Objects

### Attribut Regex


| AttributeName | Validation Regex |
| --- | --- |
| ButtonPosition | ^(left|right)$ |
| ButtonTheme | ^(raised|icon|flat)$ |
| ButtonType | ^(default|primary|accent|warning)$ |
| SiteType | ^(administration|batch|create|external|get|home|list|olist|profile|timeline|wizard)$<br /> |
| SortDirection | ^(asc|desc)$ |





### Navigation Bar Resource

Icons:[Icons - Material Design](https://material.io/resources/icons/?style=baseline)

### Home Page Resource


### Action Bar Resource

![](img-30-7e9a16acedbf453d9901527f4dc24faf.png)



### Resource Control Display Configuration


### Search Scope Resource


### UI Module

UI Modules are module configurations to export und import data or configuration modules. E.g. UI Modules can be used to move data from development to production environments.


- Version: Version of the Module
- DataType: Defines if the module contains configuration resources (schema, policies, portal, ...) or data resources (user, groups, ...)
- DeactivatePolicy: If set the Import function will deactivate all related policies starting workflows when importing the module.
- Type: Defines if the module data is selected by a xpath filter or manually
- Filter: If type is set to Calculated then this xpath filter is used to define the resources included in the module
- Resources: If type is set to Manually the selected resources are included in the module
- Dependencies: The data of this dependency modules will be removed of the result set of this module.
- ImportConfig: You can upload the import config to then import the data to the current system
- ExportConfig: When exporting data, the data will be stored here to be available to download.
- ChangeConfig: Contains the delta changes necessary for the module
When using the Export function, the selected resources will be exported to a config.json stored in the attribute ExportConfig, where it can be downloaded.

When using the Import function, the data previously uploaded in ImportConfig will be applied to the system.

When using the Preview function, the data currently stored in ExportConfig and ImportConfig will be compared to generate a preview of changes which would be applied when using the Import function.

The data generated and imported in UI modules is a json representation of resources.