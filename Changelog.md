# Changelog

### Identity Director 2021.3.1

**Features**

-


**Bugfixes**

- UocProcessDesigner - ID Generator Activity Bugfix
-
**Localization**

-



### Identity Director 2020.28.1

**Features**

- MIM SP2 Compatibility (4.6.34.0)
- View Type 'External Site' now available
- View Type 'Batch Wizard' now available
- AttributeTypeDescription - added attribute to define DefaultFilename of Binary attributes
- Removed all duplicate String Resources
- Default Configuration - now available in DE
- Creation of multiple home sites now possible
- Request - Parent Request now included in RCDC and Timeline
- Request - Error Message now included in RCDC and Timeline
- AttributeTypeDescription - now possible to search for Name
- New default Configuration for Approval objects
- New default Configuration for DomainConfiguration objects
- New default Configuration for ForestConfiguration objects
- Added ActionBarConfigurations to switch between schema related resources
- UIError - are now expiring after 30 days
- URLID attributes are now checking for correct syntax
- Explanation of '*' setting in management policy rules
- Explanation of ActionType options in management policy rules
- CSV Export for UocFilterBuilder
- Default configuration for Requests
- Default wizards for Join/Leave
- UocFilterBuilder - support for PermittedObjectTypes
- UocFilterBuilder - support for PermittedAttributes
- Added Wizard: (ResourceTypeDescription) View Bindings
- Added Wizard: (AttributeTypeDescription) View Bindings
- Added 'Used In' Tab in AttributeTypeDescription RCDC
- Added 'Used In' Tab in ResourceTypeDescription RCDC
- Added 'Cancel Request' Wizard
- Added UseDescription, UseHint and TimeZone in UIConfiguration RCDC
- Wizard/Batch dialogs with same name get combined in the user interface
- Google fonts are now stored locally
- New workflow available: ID Generator (Used to generate truly unique IDs over multiple service instances)
- Timeline - icon color changed depending on RequestStatus
- UocSummary - support for FilteredAttributes


**Bugfixes**

- UocProcessDesigner - Error when deleting all activities in existing workflow
- UocProcessDesigner - Error when using Run Powershell Script Activity and providing multiline script with workflow
- UocProcessDesigner - Error when not specifying Actor (Service is now default)
- UocProcessDesigner - It was not possible to specify the delay string in the Delay Activity in the correct format e.g. "00:30:00"
- UocProcessDesigner - Activities did not show up immediately after creation
- ManagementPolicyRule - Creation of transition policies now working without explicitly setting Grant Right
- UIError - Removed Workflow from Person - control - ID: UIError which was producing PostProcessingErrors
- LocalizedAllowedValues - fixed edge cases, sometimes last character was missing
- FilterBuilder - contains now working in all cases
- Translation - Create resource error message was saying 'Update' instead of 'Create'
- MaxLength Error Message not showing
- using only defaultApprove or defaultReject without defaultEdit was not displaying Checkboxes in the list
- SearchScope - UsageKeyword now required
- notification when page is closing without saving
- NavigationBar - Ctrl Click does not work
- Approve and Reject action bar configurations now trigger selection in tables
- Filterbuilder now also accepts True, False, TRUE and FALSE
- < > now working in Set Filters
- After update approval the wait spinner was not going away due to missing change detection
**Localization**

- Added translation for UocFileUpload
- Added translation for Ignore
- Added translation for DefaultFileName
- Added translation for max length error message in text controls
- Added translation for regex error message in text controls



### Identity Director 2020.4.0

**Features**

- CSV Export for datatables


**Bugfixes**

- UocNumericBox - Maximum set to Integer maximum
- UocCheckBox - Boundary for Text fixed
- Advanced View - In wizards dialog was always switching to first tab after editing a boolean value


### Identity Director 2019.39.0

**Features**

- Confirmation dialog when
- HomePage: Icons are now clickable and refer to the main HomePageConfiguration
- Usability improvements in Approval/Reject dialog
- HomePage: Wizards can now be used on Homepage - Target Object automatically is the current user in this case


**Bugfixes**

- Advanced View - In wizards dialog was always switching to first tab after editing any value
- Bugfix: Approval dialog


### Identity Director 2019.31.0

**Features**

- Synchronization Rules are now available
- Support for Synchronization Rule Custom Expressions
- UIError object are now removed after 30 days
- Used in list in Sets and Workflows
- Buttons in Filterbuilder are now identical to other dialogs
**Bugfixes**

- Overwrite of Uniqueness Validation now working
- Default Actor fix in workflows
- UocFileDownload, UocFileUpload bugfix in IE



### Identity Director 2019.27.4

**Bugfixes**

- Attribute Flows with only String Constants
- Boolean Default Value False for Synchronization Rules
- New MV attributes in Attribute Flow Picker


### Identity Director 2019.27.3

**Bugfixes**

- UocOutboundAttributeFlowControl introduced
- UocInitialAttributeFlowControl introduced
- Update of Synchronization Rule RCDC's
- Multivalue UocIdentityPicker and UocListView Bugfix


### Identity Director 2019.27.2


**Bugfixes**

- Synchronization Rule RCDC Update
- Management Policy Rule RCDC Update
- Request Handling Standard RCDC & SearchScope Update


### Identity Director 2019.27.1

**Bugfixes**

- Date localization fix in Internet Explorer


### Identity Director 2019.27.0

**Features**

- Datetime values are now displayed in the local format, independently of the installed language packs (de, en available, additional languages have to be requested)
- Datetime values can now be saved and parsed in the local format
- Datetime values are displayed according to the users timezone and if the user has no timezone accorcing to the system's timezone defined in UIConfiguration
- Sets and Workflows have a new tab with all the management policy rules in which they are used
- Manipulation of multivalue strings in advanced view
- Regular expressions from attributes are now used
- UocLabel now works with Source property
- Changed Type of ObjectID in Advanced View from Identity Picker to Label
- UocRadioButtonList & UocDropDownList now works with MultiValue String attributes - always uses first element to store and get value
- UIConfiguration: Use Description, Use Hint - activates the label equivalent as in the old MIM Portal in addition to tooltips
- Direct link to filterbuilder with search icon in header for users in standard Administrators Set


**Bugfixes**

- String Resources updated (Including all values needed for old MIM Portal)

- If list site was only triggered by home page resources the site would not work

- Multivalue Dialog Delete Tooltip

- Approval dialog reference values are now linking to the object

- FilterBuilder is auto refreshing now when selecting or deselecting attributes to display



### Identity Director 2019.11.0

**Bugfixes**

- %Today% now working in IE and Firefox
- DropDownList support Filter Input
- Timeline Detail now displays exact Date
**Features**

- Advanced View shows SystemName on hover
- Versionnr on bottom of page
- Timeline and RequestSummary can now display deleted attributes
- Timeline Detail now displays link to parent request if available
- Timeline Dates are localized (de, en available, additional languages have to be requested)

### Identity Director 2019.6.0

**Features**

- MIMWAL Update


### Identity Director 2018.49.0

**Bugfixes**

- String Resources updated (Including all values needed for old MIM Portal)



### Identity Director 2018.46.1

**Features**

- UocOutboundScopeFilterControl
- UocConnectedSystemScopeControl
- UocRelationshipCriteriaControl
- UocSyncRuleParameterControl


**Bugfixes**

- Create HomepageConfiguration now working (previously RCDC not found)



### Identity Director 2018.46.0

**Features**

- <<<CANNOT CONVERT font>>>
    - Generate Unique Value
    - Run Power Shell Script
    - Verify Request



**Bugfixes**

- 500 Error in IE when clicking on NavBar
- Equivalence Expressions: Now supporting 'a+b' values
- Equivalence Expressions: Now supporting Number attributes

### Identity Director 2018.45.0

**Features**

- <<<CANNOT CONVERT font>>>
    - Create Resource
    - Update Resource
    - Delete Resource
    - Send E-Mail Notification
    - Add Delay
    - Request Approval

**Bugfixes**

- UocMultiSelect (Slight Alignment fix)



### Identity Director 2018.44.0

**Features**

- <<<CANNOT CONVERT font>>>
    - <<<CANNOT CONVERT font>>>
    - <<<CANNOT CONVERT font>>>
    - <<<CANNOT CONVERT font>>>

- <<<CANNOT CONVERT font>>>
- <<<CANNOT CONVERT font>>>
- <<<CANNOT CONVERT font>>>
- <<<CANNOT CONVERT font>>>
- <<<CANNOT CONVERT font>>>
- <<<CANNOT CONVERT font>>>
- <<<CANNOT CONVERT font>>>
    - <<<CANNOT CONVERT font>>>

**Bugfixes**

- Advanced View (Numeric Value Range)
- Advanced View (Multivalue Text is now shown with an appropriate control)
- <<<CANNOT CONVERT font>>>
- Administration
- History bugfix (Create RCDC Captions where shown as <Unknown>)
- Search (Numeric Attributes were crashing the site when using in a search scope)
- HomePageConfiguration: Size Adjustment (Icon is now correctly displayed if there is only one main Home Page Configuration)
- Wizard: Caption now get's correctly displayed on create
- Converted Default MIM Portal RCDC's were producing DisplayName () Changes with null values - not happening any more
- Localization
- UocFileUpload


### Identity Director 2018.29.0

**Features**

- Approve/Reject Dialogs – several UI improvements
- Create Update Spinner
- Multiple Home Sites
- Link to External Pages
- Batch Wizards
- UocTextBox – new Property RegularExpressionErrorMessage
- UocIdentityPicker – searchtext gets forwarded to dialog if necessary
- UocDropDownList – now working with multivalue string attributes
- UocDropDownList – now working with LocalizedAllowedValues

**Localization**

- De-de (Lokalisierung vervollständigt)

**Bugfixes**

- UocCommonMultiValueControl (Remove and Add together not working)
- Advanced View (Numeric Value Range)
- Overview / Summary / Timeline (Hide binary object data)
- CtrlFilterbuilder – several small changes for better experience
- UocActionBar – timeline only on second klick working
- Wizard – several small bugfixes
- UocListView – now working with filters in create wizard
- Detail\Wizard - TypeError when quering attributes of objects without read permission


### Identity Director 2018.24.0

**Bugfixes**

- When single value id picker usage keywords are returning multiple searchscopes, objects can only appear once in the result list
- Fileupload control now works with localized resources
- Concat expression is always creating an change event
- When references are null, nested object bindings are also returning null
- RadioButton & Dropdown, if no source specified string datatype is assumed
- RadioButton & Dropdown, if default Value-, Caption- and HintPath, DisplayName is set
- Reference attribute entered as search attribute -> ignored
- http errors displayed in dialogs no longer cause 500 sites
- Fatal errors in dialogs always ended in home page instead of last view
- History breadcrumb now changed to observable for faster creation and live updates- website title too
- Identity Picker open chip in new tab fixed working for not /ui
- Equivalence Expressions now working when there are spaces at the beginning or end
- Added Overlay to back to top button, IE Alignment issue
- Datatable footer format
- Datatable loading was always resizing
- Datatable horizontal scroll was not working
- Added Ctrl-Click option to single value id picker
- SearchScopes are now working even if now attributes to display are specified
- DefaultValue was not working when control was not visible on dialog build

**Changes**

- Previously null booleans got value false in edit mode - now the value stays at false
**Features**

- Datatable is now showing a loaded time at the bottom
- Groupings can now be disabled in Non-Wizard Mode
- Update of core architecture
- Website title now includes current app position
- Back to top button for dialogs and wizards
- MUSTAPPLY switch for concat expression (useful for filter concats in listviews)
- Error Logging - errors are reported to the mim service (UI Error)
**Error**

- Added error message for missing bindings
- Added error message for non-read-only nested object bindings
- RadioButton & Dropdown - ItemSource property is invalid
- Added error message for missing dialog configuration
- Added error message for missing wizard configuration



### Identity Director 2018.22.2

**Features**
Datetime control is reacting to DateTimeFormat property in view mode too

### Identity Director 2018.22.1

**Bugfixes**
Environment variable %Today% format was not compatible with UocDatePicker controls.

### Identity Director 2018.21.1

**Bugfixes**

- UocData controls weren't working in create and modify wizards when using the wizard multiple times in a row.