# UocFileUpload

The file upload control enables users to upload files from their local system to the server, supporting various file types including images, documents, and binary data. It provides a complete file management interface with preview capabilities for images.

## Overview

The UocFileUpload offers:
- **File Selection**: Browse and select files from local system
- **Type Filtering**: Restrict to specific file types
- **Size Limits**: Enforce maximum file sizes
- **Image Preview**: Display uploaded images inline
- **Binary Support**: Handle both text and binary files
- **Progress Indication**: Upload progress feedback
- **Validation**: File type and size validation
- **Fallback Images**: Default images when none uploaded

## Control Attributes

| Attribute | Required | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| my:TypeName | Yes | String | - | Must be "UocFileUpload" |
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
| **Source** | Binding | Yes* | - | Data source for file content |
| **Target** | Binding | Yes* | - | Data target for saving file |
| **Value** | Binding | No** | - | Combined source/target (legacy) |
| **Required** | Boolean | No | false | Makes file upload mandatory |
| **ReadOnly** | Boolean | No | false | Disables file selection |

*Use either Source/Target OR Value
**Legacy property - acts as both Source and Target

### File Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ContentType** | String | No | Binary | File storage type: "Text", "Binary", or "Image" |
| **MaxFileSize** | String | No | 1 | Maximum file size in MB (e.g., "5" for 5MB) |
| **AllowedFileTypes** | String | No | All | Semicolon-separated file extensions |
| **PromptedFileName** | String | No | - | Suggested filename for download |
| **AutoUpload** | Boolean | No | false | Upload immediately on selection |

### Display Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| **ImageUrl** | String | No | - | Default/fallback image URL |
| **AlternateText** | String | No | - | Alt text for images |
| **PromptedForNoValue** | String | No | - | Text when no file uploaded |
| **MaxHeight** | Integer | No | - | Maximum preview height (pixels) |
| **MaxWidth** | Integer | No | - | Maximum preview width (pixels) |
| **ShowPreview** | Boolean | No | true | Display image preview |
| **ShowFileInfo** | Boolean | No | true | Display file name and size |

## Usage Examples

### Basic File Upload

```xml
<my:Control my:TypeName="UocFileUpload" 
            my:Name="DocumentUpload"
            my:Caption="Upload Document">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="ContentType" my:Value="Binary"/>
    <my:Property my:Name="MaxFileSize" my:Value="10"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Document}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Document}"/>
  </my:Properties>
</my:Control>
```

### Profile Photo Upload

```xml
<my:Control my:TypeName="UocFileUpload" 
            my:Name="PhotoUpload"
            my:Caption="{Binding Source=schema, Path=Photo.DisplayName}"
            my:Description="Upload profile photo"
            my:RightsLevel="{Binding Source=rights, Path=Photo}">
  <my:Properties>
    <my:Property my:Name="ContentType" my:Value="Image"/>
    <my:Property my:Name="AllowedFileTypes" my:Value="*.jpg;*.jpeg;*.png;*.gif;*.bmp"/>
    <my:Property my:Name="MaxFileSize" my:Value="2"/>
    <my:Property my:Name="MaxHeight" my:Value="200"/>
    <my:Property my:Name="MaxWidth" my:Value="200"/>
    <my:Property my:Name="ImageUrl" my:Value="user/ic_person.png"/>
    <my:Property my:Name="AlternateText" my:Value="Profile Photo"/>
    <my:Property my:Name="PromptedForNoValue" my:Value="Click to upload photo"/>
    <my:Property my:Name="Value" my:Value="{Binding Source=object, Path=Photo}"/>
  </my:Properties>
</my:Control>
```

### Resume Upload with Validation

```xml
<my:Control my:TypeName="UocFileUpload" 
            my:Name="ResumeUpload"
            my:Caption="Upload Resume">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="ContentType" my:Value="Binary"/>
    <my:Property my:Name="AllowedFileTypes" my:Value="*.pdf;*.doc;*.docx;*.txt"/>
    <my:Property my:Name="MaxFileSize" my:Value="5"/>
    <my:Property my:Name="PromptedFileName" my:Value="resume.pdf"/>
    <my:Property my:Name="PromptedForNoValue" my:Value="Please upload your resume (PDF preferred)"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Resume}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Resume}"/>
  </my:Properties>
</my:Control>
```

### Certificate Upload

```xml
<my:Control my:TypeName="UocFileUpload" 
            my:Name="CertificateUpload"
            my:Caption="Security Certificate">
  <my:Properties>
    <my:Property my:Name="ContentType" my:Value="Binary"/>
    <my:Property my:Name="AllowedFileTypes" my:Value="*.cer;*.crt;*.pem;*.pfx;*.p12"/>
    <my:Property my:Name="MaxFileSize" my:Value="1"/>
    <my:Property my:Name="AutoUpload" my:Value="true"/>
    <my:Property my:Name="ShowFileInfo" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Certificate}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Certificate}"/>
  </my:Properties>
</my:Control>
```

### Company Logo Upload

```xml
<my:Control my:TypeName="UocFileUpload" 
            my:Name="LogoUpload"
            my:Caption="Company Logo">
  <my:Properties>
    <my:Property my:Name="ContentType" my:Value="Image"/>
    <my:Property my:Name="AllowedFileTypes" my:Value="*.png;*.jpg;*.svg"/>
    <my:Property my:Name="MaxFileSize" my:Value="1"/>
    <my:Property my:Name="MaxHeight" my:Value="100"/>
    <my:Property my:Name="MaxWidth" my:Value="300"/>
    <my:Property my:Name="ImageUrl" my:Value="layoutAssets/default-logo.png"/>
    <my:Property my:Name="ShowPreview" my:Value="true"/>
    <my:Property my:Name="AlternateText" my:Value="Company Logo"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=CompanyLogo}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=CompanyLogo}"/>
  </my:Properties>
</my:Control>
```

### Text File Upload

```xml
<my:Control my:TypeName="UocFileUpload" 
            my:Name="ConfigUpload"
            my:Caption="Configuration File">
  <my:Properties>
    <my:Property my:Name="ContentType" my:Value="Text"/>
    <my:Property my:Name="AllowedFileTypes" my:Value="*.txt;*.json;*.xml;*.yaml;*.yml"/>
    <my:Property my:Name="MaxFileSize" my:Value="1"/>
    <my:Property my:Name="PromptedForNoValue" my:Value="Upload configuration file"/>
    <my:Property my:Name="ShowFileInfo" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=ConfigurationData}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=ConfigurationData}"/>
  </my:Properties>
</my:Control>
```

### Signature Image Upload

```xml
<my:Control my:TypeName="UocFileUpload" 
            my:Name="SignatureUpload"
            my:Caption="Digital Signature"
            my:ExpandArea="true">
  <my:Properties>
    <my:Property my:Name="ContentType" my:Value="Image"/>
    <my:Property my:Name="AllowedFileTypes" my:Value="*.png;*.jpg;*.gif"/>
    <my:Property my:Name="MaxFileSize" my:Value="0.5"/>
    <my:Property my:Name="MaxHeight" my:Value="80"/>
    <my:Property my:Name="MaxWidth" my:Value="250"/>
    <my:Property my:Name="ImageUrl" my:Value="layoutAssets/signature-placeholder.png"/>
    <my:Property my:Name="AlternateText" my:Value="Signature"/>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Signature}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Signature}"/>
  </my:Properties>
</my:Control>
```

## Common Patterns

### Employee Photo Management

```xml
<my:Control my:TypeName="UocFileUpload" 
            my:Name="EmployeePhoto"
            my:Caption="Employee Photo">
  <my:Properties>
    <my:Property my:Name="ContentType" my:Value="Image"/>
    <my:Property my:Name="AllowedFileTypes" my:Value="*.jpg;*.jpeg;*.png"/>
    <my:Property my:Name="MaxFileSize" my:Value="2"/>
    <my:Property my:Name="MaxHeight" my:Value="150"/>
    <my:Property my:Name="MaxWidth" my:Value="150"/>
    <!-- Default avatar based on gender -->
    <my:Property my:Name="ImageUrl" 
                 my:Value="%EXP_{Binding Source=object, Path=Gender} == 'M' ? 
                          'user/male-avatar.png' : 'user/female-avatar.png'_END%"/>
    <my:Property my:Name="AlternateText" my:Value="{Binding Source=object, Path=DisplayName}"/>
    <my:Property my:Name="Value" my:Value="{Binding Source=object, Path=Photo}"/>
  </my:Properties>
</my:Control>
```

### Document Library

```xml
<!-- Multiple document types with specific validation -->
<my:Grouping my:Name="Documents" my:Caption="Required Documents">
  <!-- ID Document -->
  <my:Control my:TypeName="UocFileUpload" my:Name="IDDocument">
    <my:Properties>
      <my:Property my:Name="Required" my:Value="true"/>
      <my:Property my:Name="AllowedFileTypes" my:Value="*.pdf;*.jpg;*.png"/>
      <my:Property my:Name="MaxFileSize" my:Value="5"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=IDDocument}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=IDDocument}"/>
    </my:Properties>
  </my:Control>
  
  <!-- Contract -->
  <my:Control my:TypeName="UocFileUpload" my:Name="Contract">
    <my:Properties>
      <my:Property my:Name="AllowedFileTypes" my:Value="*.pdf;*.docx"/>
      <my:Property my:Name="MaxFileSize" my:Value="10"/>
      <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=Contract}"/>
      <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=Contract}"/>
    </my:Properties>
  </my:Control>
</my:Grouping>
```

### Badge Photo with Requirements

```xml
<my:Control my:TypeName="UocFileUpload" 
            my:Name="BadgePhoto"
            my:Caption="Badge Photo">
  <my:Properties>
    <my:Property my:Name="Required" my:Value="true"/>
    <my:Property my:Name="ContentType" my:Value="Image"/>
    <my:Property my:Name="AllowedFileTypes" my:Value="*.jpg;*.jpeg"/>
    <my:Property my:Name="MaxFileSize" my:Value="1"/>
    <!-- Enforce aspect ratio -->
    <my:Property my:Name="MaxHeight" my:Value="300"/>
    <my:Property my:Name="MaxWidth" my:Value="240"/>
    <my:Property my:Name="PromptedForNoValue" 
                 my:Value="Upload passport-style photo (240x300px, max 1MB)"/>
    <my:Property my:Name="Source" my:Value="{Binding Source=object, Path=BadgePhoto}"/>
    <my:Property my:Name="Target" my:Value="{Binding Source=object, Path=BadgePhoto}"/>
  </my:Properties>
</my:Control>
```

## Image URL Configuration

The ImageUrl property supports multiple sources:

```xml
<!-- Absolute URL -->
<my:Property my:Name="ImageUrl" my:Value="http://www.example.com/image.png"/>

<!-- HTTPS URL -->
<my:Property my:Name="ImageUrl" my:Value="https://www.example.com/image.jpg"/>

<!-- Relative to layoutAssets folder -->
<my:Property my:Name="ImageUrl" my:Value="default-avatar.png"/>

<!-- Subdirectory in layoutAssets -->
<my:Property my:Name="ImageUrl" my:Value="user/ic_person.png"/>
```

## Troubleshooting

### Issue: File Not Uploading

**Cause**: File exceeds size limit or wrong type.

**Solution**: Check MaxFileSize and AllowedFileTypes:
```xml
<my:Property my:Name="MaxFileSize" my:Value="10"/>
<my:Property my:Name="AllowedFileTypes" my:Value="*.pdf;*.doc;*.docx"/>
```

### Issue: Image Not Displaying

**Cause**: Wrong ContentType or missing preview settings.

**Solution**: Set ContentType to Image and configure display:
```xml
<my:Property my:Name="ContentType" my:Value="Image"/>
<my:Property my:Name="ShowPreview" my:Value="true"/>
<my:Property my:Name="MaxHeight" my:Value="200"/>
```

### Issue: Default Image Not Showing

**Cause**: ImageUrl path incorrect.

**Solution**: Verify path relative to layoutAssets:
```xml
<!-- File must exist in /layoutAssets/user/ folder -->
<my:Property my:Name="ImageUrl" my:Value="user/default.png"/>
```

### Issue: File Type Not Accepted

**Cause**: Extension not in AllowedFileTypes list.

**Solution**: Add extension to allowed list:
```xml
<!-- Use semicolons, include asterisk and dot -->
<my:Property my:Name="AllowedFileTypes" my:Value="*.gif;*.jpg;*.jpeg;*.png"/>
```

### Issue: Upload Progress Not Showing

**Cause**: AutoUpload disabled or network issues.

**Solution**: Enable AutoUpload for immediate feedback:
```xml
<my:Property my:Name="AutoUpload" my:Value="true"/>
```

## Performance Tips

1. **Limit File Sizes** appropriately for your use case
2. **Compress Images** server-side after upload
3. **Use Appropriate ContentType** (Text for text files)
4. **Implement Lazy Loading** for image previews
5. **Cache Default Images** in layoutAssets
6. **Validate Client-Side** before upload

## Security Considerations

1. **Validate File Types** server-side
2. **Scan for Malware** on uploaded files
3. **Limit Upload Sizes** to prevent DoS
4. **Sanitize Filenames** before storage
5. **Store Outside Web Root** when possible
6. **Use Separate Domain** for user uploads

## Accessibility

- Keyboard accessible browse button
- Screen reader support for file selection
- Alternative text for images
- Clear validation messages
- Keyboard shortcuts:
  - `Tab`: Navigate to control
  - `Space/Enter`: Open file browser
  - `Escape`: Cancel selection

## Browser Compatibility

- Chrome: ✅ Full support
- Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- IE11: ⚠️ Limited (basic functionality, no preview)

## File Size Format

Specify size in MB as a string:
- `"1"` = 1 MB
- `"0.5"` = 500 KB
- `"10"` = 10 MB
- `"100"` = 100 MB

## Related Controls

- [UocFileDownload](UocFileDownload) - For downloading files
- [UocPictureBox](UocPictureBox) - For displaying images only
- [UocTextBox](UocTextBox) - For text/URL input
- [UocHyperLink](UocHyperLink) - For file download links

## Next Steps

- [Control Properties Matrix](Control-Properties-Matrix) - Complete property reference
- [Data Sources and Bindings](Data-Sources---Bindings) - Understanding file bindings
- [Advanced Patterns](Advanced-Patterns) - Complex file handling scenarios
- [Security Best Practices](Advanced-Configurations#security) - File upload security