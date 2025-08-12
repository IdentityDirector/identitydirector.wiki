# API Reference

Identity Director interacts with the Microsoft Identity Manager (MIM) Service through REST APIs. This reference documents the endpoints, authentication, request/response formats, and error handling patterns.

## Authentication

### Windows Authentication (On-Premise)
Identity Director uses Windows Authentication with Kerberos delegation for on-premise deployments.

```http
GET /resources HTTP/1.1
Host: identity-director.contoso.com
Authorization: Negotiate YII...
```

### Azure AD Authentication (Cloud)
For cloud deployments, Identity Director uses MSAL (Microsoft Authentication Library) with OAuth 2.0.

```http
GET /resources HTTP/1.1
Host: identity-director.azurewebsites.net
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsI...
```

#### Token Management
```typescript
// MSAL Token Acquisition
const tokenRequest = {
  scopes: ["https://graph.microsoft.com/.default"],
  account: account
};

const response = await msalInstance.acquireTokenSilent(tokenRequest);
const accessToken = response.accessToken;
```

## Base URL Structure

### On-Premise
```
https://identity-director.contoso.com/api/
```

### Cloud
```
https://identity-director.azurewebsites.net/api/
```

## Core Resource Endpoints

### Get Resource by ID
Retrieve a single resource by its ObjectID.

```http
GET /api/resources/{objectId}
```

**Parameters:**
- `objectId` (required): GUID - The ObjectID of the resource

**Response:**
```json
{
  "ObjectID": "12345678-1234-1234-1234-123456789012",
  "DisplayName": "John Doe",
  "AccountName": "jdoe",
  "ObjectType": "Person",
  "Email": "john.doe@contoso.com",
  "Department": "Engineering",
  "Manager": {
    "ObjectID": "87654321-4321-4321-4321-210987654321",
    "DisplayName": "Jane Manager"
  }
}
```

### Search Resources
Search for resources using XPath queries.

```http
POST /api/resources/search
Content-Type: application/json

{
  "xpath": "/Person[starts-with(DisplayName, 'John')]",
  "attributes": ["DisplayName", "AccountName", "Email"],
  "maxResults": 100
}
```

**Request Body:**
- `xpath` (required): XPath filter expression
- `attributes` (optional): Array of attributes to return
- `maxResults` (optional): Maximum number of results (default: 50, max: 1000)

**Response:**
```json
{
  "results": [
    {
      "ObjectID": "12345678-1234-1234-1234-123456789012",
      "DisplayName": "John Doe",
      "AccountName": "jdoe",
      "Email": "john.doe@contoso.com"
    }
  ],
  "totalCount": 1,
  "hasMore": false
}
```

### Create Resource
Create a new resource.

```http
POST /api/resources
Content-Type: application/json

{
  "ObjectType": "Person",
  "DisplayName": "New User",
  "AccountName": "newuser",
  "Email": "newuser@contoso.com"
}
```

**Response:**
```json
{
  "ObjectID": "new-guid-here",
  "DisplayName": "New User",
  "AccountName": "newuser",
  "ObjectType": "Person"
}
```

### Update Resource
Update an existing resource using PATCH semantics.

```http
PATCH /api/resources/{objectId}
Content-Type: application/json

{
  "DisplayName": "Updated Name",
  "Department": "Marketing"
}
```

### Delete Resource
Delete a resource.

```http
DELETE /api/resources/{objectId}
```

**Response:**
```http
HTTP/1.1 204 No Content
```

## Configuration Endpoints

### Get Dialog Configuration
Retrieve ViewConfiguration for a specific object type.

```http
GET /api/configuration/dialog/{objectType}?usage={usage}
```

**Parameters:**
- `objectType` (required): The object type (Person, Group, etc.)
- `usage` (optional): Configuration usage (Edit, Create, Wizard)

**Response:**
```json
{
  "ObjectID": "config-guid",
  "DisplayName": "Person Edit Configuration",
  "ConfigurationData": "<my:ObjectControlConfiguration>...</my:ObjectControlConfiguration>",
  "StringResources": "<?xml version=\"1.0\"?>...",
  "ObjectType": "Person",
  "UsageKeyword": "Edit"
}
```

### Get Schema Information
Retrieve schema definition for an object type.

```http
GET /api/schema/{objectType}
```

**Response:**
```json
{
  "ObjectType": "Person",
  "Attributes": {
    "DisplayName": {
      "DisplayName": "Display Name",
      "Description": "The display name of the person",
      "DataType": "String",
      "Multivalued": false,
      "Required": true
    },
    "Email": {
      "DisplayName": "Email Address",
      "Description": "Primary email address",
      "DataType": "String",
      "StringRegex": "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$"
    }
  }
}
```

## User Context Endpoints

### Get Current User
Get information about the currently authenticated user.

```http
GET /api/user/current
```

**Response:**
```json
{
  "ObjectID": "user-guid",
  "DisplayName": "Current User",
  "AccountName": "currentuser",
  "Email": "user@contoso.com",
  "Roles": ["Employee", "Manager"],
  "Permissions": {
    "Person": ["Read", "Create"],
    "Group": ["Read"]
  }
}
```

### Get User Permissions
Get permissions for a specific resource.

```http
GET /api/user/permissions/{objectId}
```

**Response:**
```json
{
  "ObjectID": "resource-guid",
  "Permissions": {
    "DisplayName": ["Read", "Modify"],
    "AccountName": ["Read"],
    "Email": ["Read", "Modify"],
    "Manager": ["Read"]
  }
}
```

## Validation Endpoints

### Validate Uniqueness
Check if a value is unique for a specific attribute.

```http
POST /api/validation/uniqueness
Content-Type: application/json

{
  "objectType": "Person",
  "attribute": "AccountName",
  "value": "testuser",
  "excludeObjectId": "current-object-guid"
}
```

**Response:**
```json
{
  "isUnique": false,
  "conflicts": [
    {
      "ObjectID": "existing-guid",
      "DisplayName": "Existing User"
    }
  ]
}
```

### Validate Expression
Evaluate an expression for a resource.

```http
POST /api/validation/expression
Content-Type: application/json

{
  "expression": "{Binding Source=object, Path=Department} = 'Engineering'",
  "resourceId": "resource-guid"
}
```

**Response:**
```json
{
  "result": true,
  "evaluatedExpression": "'Engineering' = 'Engineering'"
}
```

## Workflow Endpoints

### Submit Request
Submit a request that triggers workflows.

```http
POST /api/requests
Content-Type: application/json

{
  "RequestType": "Create",
  "TargetObjectType": "Person",
  "Changes": {
    "DisplayName": "New Employee",
    "AccountName": "newemployee",
    "Department": "Engineering"
  }
}
```

**Response:**
```json
{
  "RequestID": "request-guid",
  "Status": "Submitted",
  "TargetObjectID": "target-guid",
  "EstimatedCompletion": "2024-01-15T10:30:00Z"
}
```

### Get Request Status
Check the status of a request.

```http
GET /api/requests/{requestId}
```

**Response:**
```json
{
  "RequestID": "request-guid",
  "Status": "Completed",
  "TargetObjectID": "target-guid",
  "CreatedTime": "2024-01-15T10:00:00Z",
  "CompletedTime": "2024-01-15T10:05:00Z",
  "WorkflowInstances": [
    {
      "WorkflowDefinitionId": "workflow-guid",
      "Status": "Completed",
      "Activities": []
    }
  ]
}
```

## Error Handling

### HTTP Status Codes

| Code | Meaning | Description |
|------|---------|-------------|
| 200 | OK | Successful request |
| 201 | Created | Resource created successfully |
| 204 | No Content | Successful delete or update with no content |
| 400 | Bad Request | Invalid request format or parameters |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Resource conflict (uniqueness violation) |
| 422 | Unprocessable Entity | Validation error |
| 500 | Internal Server Error | Server error |

### Error Response Format
```json
{
  "error": {
    "code": "ValidationError",
    "message": "The email address is already in use",
    "details": [
      {
        "field": "Email",
        "message": "Email must be unique",
        "value": "test@contoso.com"
      }
    ],
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "correlation-id"
  }
}
```

### Common Error Codes

| Code | Description |
|------|-------------|
| `AuthenticationError` | Invalid credentials |
| `AuthorizationError` | Insufficient permissions |
| `ValidationError` | Data validation failed |
| `ResourceNotFound` | Requested resource doesn't exist |
| `UniquenessCviolation` | Unique constraint violated |
| `WorkflowError` | Workflow execution failed |
| `SchemaError` | Schema validation failed |

## Rate Limiting

API calls are limited to prevent abuse:

- **Authenticated users**: 1000 requests per hour
- **Search endpoints**: 100 requests per hour
- **Bulk operations**: 50 requests per hour

Rate limit headers are included in responses:
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1642248000
```

## SDK Examples

### JavaScript/TypeScript
```typescript
class IdentityDirectorAPI {
  constructor(private baseUrl: string, private token: string) {}

  async getResource(objectId: string): Promise<Resource> {
    const response = await fetch(`${this.baseUrl}/resources/${objectId}`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json'
      }
    });
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    
    return await response.json();
  }

  async searchResources(xpath: string, attributes?: string[]): Promise<SearchResult> {
    const response = await fetch(`${this.baseUrl}/resources/search`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ xpath, attributes })
    });
    
    return await response.json();
  }
}
```

### C# / .NET
```csharp
public class IdentityDirectorClient
{
    private readonly HttpClient _httpClient;
    private readonly string _baseUrl;

    public IdentityDirectorClient(string baseUrl, string token)
    {
        _baseUrl = baseUrl;
        _httpClient = new HttpClient();
        _httpClient.DefaultRequestHeaders.Authorization = 
            new AuthenticationHeaderValue("Bearer", token);
    }

    public async Task<Resource> GetResourceAsync(Guid objectId)
    {
        var response = await _httpClient.GetAsync($"{_baseUrl}/resources/{objectId}");
        response.EnsureSuccessStatusCode();
        
        var json = await response.Content.ReadAsStringAsync();
        return JsonSerializer.Deserialize<Resource>(json);
    }
}
```

### PowerShell
```powershell
function Get-IDResource {
    param(
        [Parameter(Mandatory)]
        [string]$ObjectId,
        
        [Parameter(Mandatory)]
        [string]$BaseUrl,
        
        [Parameter(Mandatory)]
        [string]$Token
    )
    
    $headers = @{
        'Authorization' = "Bearer $Token"
        'Content-Type' = 'application/json'
    }
    
    Invoke-RestMethod -Uri "$BaseUrl/resources/$ObjectId" -Headers $headers -Method Get
}
```

## Webhooks (Advanced)

Identity Director can send webhooks for resource changes:

### Webhook Registration
```http
POST /api/webhooks
Content-Type: application/json

{
  "url": "https://your-app.com/webhook",
  "events": ["resource.created", "resource.updated", "resource.deleted"],
  "filters": {
    "objectTypes": ["Person", "Group"]
  },
  "secret": "webhook-secret-key"
}
```

### Webhook Payload
```json
{
  "eventType": "resource.updated",
  "timestamp": "2024-01-15T10:30:00Z",
  "resource": {
    "ObjectID": "resource-guid",
    "ObjectType": "Person",
    "DisplayName": "Updated User"
  },
  "changes": {
    "DisplayName": {
      "oldValue": "Old Name",
      "newValue": "Updated User"
    }
  },
  "requestId": "correlation-id"
}
```

## Performance Best Practices

1. **Use Specific Attributes**: Only request attributes you need
2. **Implement Paging**: Use maxResults for large datasets
3. **Cache Schema Data**: Schema information changes rarely
4. **Batch Operations**: Group multiple changes into single requests
5. **Use ETags**: Implement conditional requests where supported
6. **Monitor Rate Limits**: Track API usage to avoid throttling

## Testing the API

### Using curl
```bash
# Get a resource
curl -X GET "https://identity-director.contoso.com/api/resources/12345678-1234-1234-1234-123456789012" \
  -H "Authorization: Bearer YOUR_TOKEN"

# Search for users
curl -X POST "https://identity-director.contoso.com/api/resources/search" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"xpath": "/Person[starts-with(DisplayName, \"John\")]"}'
```

### Using Postman
Import the Postman collection available at: `tools/postman/IdentityDirector-API.postman_collection.json`

## Support and Troubleshooting

- **API Logs**: Check IIS logs and Identity Director application logs
- **Trace Requests**: Enable detailed logging in web.config
- **CORS Issues**: Configure CORS for cross-origin requests
- **Authentication**: Verify token validity and permissions
- **Rate Limiting**: Monitor usage and implement backoff strategies

For additional support, see the [Troubleshooting Guide](Troubleshooting.md) or contact support at support@identitydirector.com.