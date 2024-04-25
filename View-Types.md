
# View Types

### Description

Explanation of the config parts which are linking to Identity Director views.
These view types can be used in:

- Navigation Bar Resources
- Home Page Resources
- Action Bar Resources
Additionally these view types can be used in following RCDC controls:

- UocListView
    - via ActionBarResources property (use as UsageKeyword in Action Bar Resource)

- UocActionBar
    - via ActionBarResources property (use as UsageKeyword in Action Bar Resource)


### Home Site

Links to the static home site

- URL ID
    - if specified only homepageresources which have the specified urlid in the usagekeywords gets displayed, if not specified all homepageresources get displayed

```
/home
/home/{urlid}
```








### Administration Site

Links to the static administration site
```
/administration
```

### Profile Site

Links to your profile
```
/get/{yourobjectid}
```

### External Site

Links to any external webpage.

- URL ID
    - This is the link to which the site will route (e.g. http://www.microsoft.com/ ) http:// or https:// required!


### List Site

Displays a list of resources

- URL ID
    - Used in the URL
    - Used to search for additional SearchScopes (UsageKeyword)

- Default Search Scope
    - Used as default SearchScope

- Action Bar Resources
    - Displayed in the action bar of the list view

```
/list/{URLID}
```

### Object List Site

Displays a list of all resources of the specified ObjectType, uses all action bar configurations and search scopes which have the object type as usage keyword

- ObjectType
```
/olist/{ObjectType}
```

### Object Site

Links to the specified object

- Object
```
/get({ObjectID}
```

### Timeline Site

Links to the timeline of the specified object

- Object
```
/timeline/{​​​ObjectID}​​​
```

### Create Wizard

Displays the specified create wizard

- URL ID
    - Used in the URL

- Create Wizard (RCDC)
```
/create/{URLID}
```

### Wizard

Displays the specified edit wizard

- URL ID
    - Used in the URL

- Wizard (RCDC)
```
/wizard/{URLID}/{ObjectID}
```

### Batch Wizard

Displays the specified batch wizard, updates all of the selected objects with the selected values. In the Dialog only the values of the first objects are available. Localized values are not available.

- URL ID
    - Used in the URL

- Wizard (RCDC)
```
/batch/{​​​​​​URLID}​​​​​​/{​​​​​​ObjectID}​​​​​​
```


### Approval Wizard

Displays the specified approval wizard.

- URL ID
    - Used in the URL

- Wizard (RCDC)
```
/approval/{​​​​URLID}​​​​/{​​​​​​​​​​​ObjectID}​​​​​​​​​​​
```

### Approval Batch Wizard

Displays the specified approval wizard, approves/rejects all of the selected objects with the specified reason.

- URL ID
    - Used in the URL

- Wizard (RCDC)
```
/approvalbatch/{​​​​​​URLID}​​​​​​/{​​​​​​​​​​​​​ObjectID}​​​​​​​​​​​​​
```


### Tree (postponed until further notice)

Displays the tree starting from the specified TreeBox

- URL ID
    - Used in the URL

- Treebox
```
/tree/{​​​URLID}​​​/{​​​ObjectIDOfStartObject}​​​
```