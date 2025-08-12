# UocDateTimeControl

The DateTime control provides comprehensive date and time selection capabilities with support for various formats, validation rules, and dynamic behaviors. It offers both calendar-based selection and direct input with intelligent parsing.

## Overview

The UocDateTimeControl offers:
- **Multiple Formats**: Date only, time only, or combined datetime
- **Smart Validation**: Min/max ranges, business day validation
- **Environment Variables**: Support for %Today%, %FromToday_X%
- **Localization**: Automatic format based on user locale
- **Keyboard Navigation**: Full keyboard support with shortcuts
- **Time Zone Support**: Optional timezone awareness

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocDateTimeControl" |
| my:Name | No | String | - | Unique identifier for the control |
| my:Caption | No | String/Binding | - | Display label for the control |
| my:Description | No | String/Binding | - | Tooltip text |
| my:RightsLevel | No | Binding | - | Permission level required |
| my:Visible | No | Boolean/Expression | true | Control visibility |
| my:Enabled | No | Boolean/Expression | true | Control enabled state |

## Properties

### Core Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **Source** | Binding | Yes* | - | Data source for the date/time value |
| **Target** | Binding | Yes* | - | Data target for saving the value |
| **Value** | Binding | No** | - | Combined source/target (legacy) |
| **Required** | Boolean | No | false | Makes selection mandatory |
| **ReadOnly** | Boolean | No | false | Disables editing |
| **DefaultValue** | String/Date | No | - | Initial value (supports %Today%, %FromToday_X%) |

*Use either Source/Target OR Value
**Deprecated - use Source/Target instead

### Format Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **DateTimeFormat** | String | No | DateTime | Format type: "DateTime", "DateOnly", "TimeOnly" |
| **DateFormat** | String | No | Auto | Date display format (e.g., "MM/dd/yyyy", "dd-MMM-yyyy") |
| **TimeFormat** | String | No | Auto | Time display format (e.g., "HH:mm", "h:mm tt") |
| **ShowCalendarButton** | Boolean | No | true | Show/hide calendar picker button |
| **ShowTimeZone** | Boolean | No | false | Display timezone selector |
| **TimeZone** | String | No | User default | Default timezone |

### Validation Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **MinValue** | Date/String | No | - | Minimum allowed date/time |
| **MaxValue** | Date/String | No | - | Maximum allowed date/time |
| **AllowPastDates** | Boolean | No | true | Allow selection of past dates |
| **AllowFutureDates** | Boolean | No | true | Allow selection of future dates |
| **AllowWeekends** | Boolean | No | true | Allow weekend selection |
| **AllowHolidays** | Boolean | No | true | Allow holiday selection |
| **ValidationErrorMessage** | String | No | - | Custom validation message |
| **BlackoutDates** | String | No | - | Comma-separated list of blocked dates |

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ShowWeekNumbers** | Boolean | No | false | Show week numbers in calendar |
| **FirstDayOfWeek** | String | No | Sunday | First day of week in calendar |
| **HighlightToday** | Boolean | No | true | Highlight today's date |
| **ShowQuickPicks** | Boolean | No | false | Show quick date selection options |
| **QuickPickOptions** | String | No | - | Custom quick pick options |

## Usage Examples

### Basic Date Selection

```xml
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="BirthDate"
            my:Caption="{Binding Source=schema, Path=BirthDate.DisplayName}"
            my:Description="{Binding Source=schema, Path=BirthDate.Description}"
            my:RightsLevel="{Binding Source=rights, Path=BirthDate}">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="DateTimeFormat" my:Value="DateOnly"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=BirthDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=BirthDate}"/>
  </my:Properties>
</my:Control>
```

### Date with Validation Range

```xml
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="StartDate"
            my:Caption="Employment Start Date">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="DateTimeFormat" my:Value="DateOnly"/>
    <my:Property my:Name="MinValue" my:Value="%Today%"/>
    <my:Property my:Name="MaxValue" my:Value="%FromToday_90%"/>
    <my:Property my:Name="AllowWeekends" my:Value="false"/>
    <my:Property my:Name="DefaultValue" my:Value="%FromToday_14%"/>
    <my:Property my:Name="ValidationErrorMessage" 
                 my:Value="Start date must be within 90 days and on a business day"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=EmployeeStartDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=EmployeeStartDate}"/>
  </my:Properties>
</my:Control>
```

### DateTime with Time Zone

```xml
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="MeetingTime"
            my:Caption="Meeting Date and Time">
  <my:Properties>
    <my:Property my:Name="DateTimeFormat" my:Value="DateTime"/>
    <my:Property my:Name="ShowTimeZone" my:Value="true"/>
    <my:Property my:Name="TimeZone" my:Value="UTC"/>
    <my:Property my:Name="DateFormat" my:Value="MMM dd, yyyy"/>
    <my:Property my:Name="TimeFormat" my:Value="HH:mm"/>
    <my:Property my:Name="MinValue" my:Value="%Today%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=MeetingDateTime}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=MeetingDateTime}"/>
  </my:Properties>
</my:Control>
```

### Time Only Selection

```xml
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="DailyBackupTime"
            my:Caption="Daily Backup Time">
  <my:Properties>
    <my:Property my:Name="DateTimeFormat" my:Value="TimeOnly"/>
    <my:Property my:Name="TimeFormat" my:Value="HH:mm"/>
    <my:Property my:Name="DefaultValue" my:Value="02:00"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=BackupTime}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=BackupTime}"/>
  </my:Properties>
</my:Control>
```

### Contract End Date with Dynamic Validation

```xml
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="ContractEnd"
            my:Caption="Contract End Date"
            my:Enabled="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor'_END%">
  <my:Properties>
    <my:Property my:Name="Required" 
                 my:Value="%EXP_{Binding Source=object, Path=EmployeeType} == 'Contractor'_END%"/>
    <my:Property my:Name="DateTimeFormat" my:Value="DateOnly"/>
    <!-- Min value based on start date -->
    <my:Property my:Name="MinValue" 
                 my:Value="%EXP_{Binding Source=object, Path=ContractStartDate} != null ? 
                          {Binding Source=object, Path=ContractStartDate} : '%Today%'_END%"/>
    <!-- Max 2 years from start -->
    <my:Property my:Name="MaxValue" my:Value="%FromToday_730%"/>
    <my:Property my:Name="DefaultValue" my:Value="%FromToday_180%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ContractEndDate}"/>
  </my:Properties>
</my:Control>
```

### Review Date with Quick Picks

```xml
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="NextReview"
            my:Caption="Next Review Date">
  <my:Properties>
    <my:Property my:Name="DateTimeFormat" my:Value="DateOnly"/>
    <my:Property my:Name="ShowQuickPicks" my:Value="true"/>
    <my:Property my:Name="QuickPickOptions" 
                 my:Value="Next Month;Next Quarter;In 6 Months;Next Year"/>
    <my:Property my:Name="MinValue" my:Value="%Today%"/>
    <my:Property my:Name="ShowWeekNumbers" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=NextReviewDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=NextReviewDate}"/>
  </my:Properties>
</my:Control>
```

### Expiration Date with Blackout Dates

```xml
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="AccessExpiration"
            my:Caption="Access Expiration Date">
  <my:Properties>
    <my:Property my:Name="DateTimeFormat" my:Value="DateOnly"/>
    <my:Property my:Name="MinValue" my:Value="%FromToday_30%"/>
    <my:Property my:Name="MaxValue" my:Value="%FromToday_365%"/>
    <!-- Block company holidays -->
    <my:Property my:Name="BlackoutDates" 
                 my:Value="2024-12-25,2024-12-26,2025-01-01"/>
    <my:Property my:Name="AllowWeekends" my:Value="false"/>
    <my:Property my:Name="ValidationErrorMessage" 
                 my:Value="Expiration must be on a business day, 30-365 days from today"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=AccessExpirationDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=AccessExpirationDate}"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Employee Lifecycle Dates

```xml
<!-- Hire Date -->
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="HireDate"
            my:Caption="Hire Date">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="DateTimeFormat" my:Value="DateOnly"/>
    <my:Property my:Name="MaxValue" my:Value="%Today%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=HireDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=HireDate}"/>
  </my:Properties>
</my:Control>

<!-- Termination Date (conditional) -->
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="TerminationDate"
            my:Caption="Termination Date"
            my:Visible="%EXP_{Binding Source=object, Path=Status} == 'Terminated'_END%">
  <my:Properties>
    <my:Property my:Name="DateTimeFormat" my:Value="DateOnly"/>
    <my:Property my:Name="MinValue" 
                 my:Value="{Binding Source=object, Path=HireDate}"/>
    <my:Property my:Name="MaxValue" my:Value="%Today%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=TerminationDate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=TerminationDate}"/>
  </my:Properties>
</my:Control>
```

### Meeting Scheduler

```xml
<!-- Meeting date/time with constraints -->
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="MeetingSchedule"
            my:Caption="Schedule Meeting">
  <my:Properties>
    <my:Property my:Name="DateTimeFormat" my:Value="DateTime"/>
    <my:Property my:Name="MinValue" my:Value="%Today%"/>
    <my:Property my:Name="AllowWeekends" my:Value="false"/>
    <!-- Business hours only (8 AM - 6 PM) -->
    <my:Property my:Name="TimeFormat" my:Value="h:mm tt"/>
    <my:Property my:Name="ShowQuickPicks" my:Value="true"/>
    <my:Property my:Name="QuickPickOptions" 
                 my:Value="Tomorrow 9AM;Tomorrow 2PM;Next Monday 10AM"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=MeetingDateTime}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=MeetingDateTime}"/>
  </my:Properties>
</my:Control>
```

### Password Expiration

```xml
<!-- Password expiration with dynamic calculation -->
<my:Control my:TypeName="UocDateTimeControl" 
            my:Name="PasswordExpiry"
            my:Caption="Password Expires"
            my:Enabled="false">
  <my:Properties>
    <my:Property my:Name="DateTimeFormat" my:Value="DateOnly"/>
    <!-- Auto-calculate 90 days from last set -->
    <my:Property my:Name="DefaultValue" 
                 my:Value="%EXP_{Binding Source=object, Path=PasswordLastSet} + 90_END%"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=PasswordExpirationDate}"/>
  </my:Properties>
</my:Control>
```

## Troubleshooting

### Issue: Date Not Saving

**Cause**: Format mismatch between control and attribute type.

**Solution**: Ensure DateTimeFormat matches the attribute:
```xml
<!-- For DateTime attributes -->
<my:Property my:Name="DateTimeFormat" my:Value="DateTime"/>
<!-- For Date-only attributes or when using %Today% -->
<my:Property my:Name="DateTimeFormat" my:Value="DateOnly"/>
<!-- For String attributes storing time -->
<my:Property my:Name="DateTimeFormat" my:Value="TimeOnly"/>
```

### Issue: Environment Variables Not Working

**Cause**: Incorrect syntax or unsupported context.

**Solution**: Use proper syntax:
```xml
<!-- Correct -->
<my:Property my:Name="DefaultValue" my:Value="%Today%"/>
<my:Property my:Name="MaxValue" my:Value="%FromToday_30%"/>
<!-- Incorrect -->
<my:Property my:Name="DefaultValue" my:Value="Today"/>
```

### Issue: Validation Not Triggering

**Cause**: Min/Max values not properly set or wrong format.

**Solution**: Ensure validation properties are properly configured:
```xml
<my:Property my:Name="MinValue" my:Value="%Today%"/>
<my:Property my:Name="MaxValue" my:Value="%FromToday_90%"/>
<my:Property my:Name="ValidationErrorMessage" 
             my:Value="Date must be within 90 days from today"/>
```

### Issue: Time Zone Issues

**Cause**: TimeOnly format with DateTime attribute stores incorrect date.

**Solution**: 
- TimeOnly format sets date to 01/01/1970 for DateTime attributes
- Use string attributes for time-only values
- Enable timezone display for clarity:
```xml
<my:Property my:Name="ShowTimeZone" my:Value="true"/>
```

## Performance Tips

1. **Use DateOnly** when time is not needed - reduces data size
2. **Avoid Complex Expressions** in Min/Max value calculations
3. **Cache Date Calculations** in hidden fields for reuse
4. **Limit Blackout Dates** to essential dates only
5. **Use DefaultValue** to reduce user input time

## Accessibility

- Full keyboard navigation support
- Screen reader compatible with ARIA labels
- Keyboard shortcuts:
  - `Tab`: Navigate between date/time fields
  - `↑/↓`: Increment/decrement selected field
  - `Space`: Open calendar picker
  - `Escape`: Close calendar picker
  - `Enter`: Select date in calendar
  - `T`: Jump to today
  - `Page Up/Down`: Previous/next month

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality, no advanced pickers)

## Related Controls

- [UocTextBox](UocTextBox) - For free-form date/time input
- [UocNumericBox](UocNumericBox) - For numeric time values
- [UocDropDownList](UocDropDownList) - For predefined time slots
- [UocSlider](UocSlider) - For time range selection

## Next Steps

- [Environment Variables](Environment-Variables) - Complete list of date variables
- [Expressions](Expressions) - Date calculations in expressions
- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Advanced Patterns](Advanced-Patterns#cross-field-validation) - Complex date validation scenarios