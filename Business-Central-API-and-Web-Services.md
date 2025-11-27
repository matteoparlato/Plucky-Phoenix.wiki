# Business Central API and Web Services

## Basics
Web services are typically created to interchange data between Business Central and external systems.  

### Architecture of a RESTful API request

Each request includes four essential parts:
1. **HTTP method** – POST, GET, PATCH, DELETE (CRUD – create, read, update, delete).  
2. **Endpoint** – the URL of the request.  
3. **Headers** – additional information in HTTP requests (e.g., authentication).  
4. **Body** – data sent in requests like PATCH or POST.

### Response status codes
- 200+ → success  
- 300+ → redirection  
- 400+ → client error  
- 500+ → server error  

### Web Services in Business Central
- Used to interchange data between Business Central and external systems.  
- Includes built-in APIs with minimal setup.  
- You can create **custom APIs** using AL object types (API pages, queries, and codeunits).

### Types of Web Services in Business Central
- **OData**
- **API**  

## OData
An open protocol to allow creation and consumption of queryable, interoperable RESTful APIs.

### OData supports:
- REST-based data services over HTTP  
- CRUD operations on tabular data models  
- RPC-oriented applications via unbound actions  
- URIs to identify resources  
- EDM (Entity Data Model)

## CRUD Operations
| Operation | AL Property | HTTP Method |
|------------|--------------|--------------|
| Create     | InsertAllowed | POST |
| Read       | Implicit      | GET |
| Update     | ModifyAllowed | PATCH |
| Delete     | DeleteAllowed | DELETE |

---

## Example: Published OData Web Service
```
https://eos-academy.eos.it:7048/EOS-ACADEMY-COMMON/ODataV4/Company('{{companyId}}')/brands
```
**Base URL** + **OData Port** + **Service Name** + **Company ID** + **Published Web Service Name**

---

## Example: OData EDMX
```
https://eos-academy.eos.it:7048/EOS-ACADEMY-COMMON/ODataV4/$metadata#brands
```

---

## API Web Services
API pages require:
- `PageType = API`
- `APIGroup`
- `APIPublisher`
- `APIVersion`
- `EntityName`
- `EntitySetName`
- `ODataKeyFields`

APIs are **automatically published** when the app is deployed.

### Example Published API
```
https://eos-academy.eos.it:7048/EOS-ACADEMY-COMMON/api/eos/academy/v1.0/companies({{companyId}})/brands
```

---

## Querying OData / API
```
entitySetName?$filter
entitySetName?$orderby
entitySetName?$top
entitySetName?$skip
entitySetName?$expand
entitySetName?$count
entitySetName?$select
```

---

## OData Unbound Actions (RPC)
Procedures marked with `[ServiceEnabled]` can be called from web services.  
The codeunit must be published manually via the “Web Services” page.

Example:
```
https://eos-academy.eos.it:7048/EOS-ACADEMY-COMMON/ODataV4/POWERWMS_Execute?company=<string>
```

---

## HTTP Request AL Objects
- `HttpClient`
- `HttpHeaders`
- `HttpContent`
- `HttpRequestMessage`
- `HttpResponseMessage`

---

## JSON
Lightweight format for storing and transporting data.

### Example:
```json
{
  "name": "John Doe",
  "age": 30,
  "birthDate": "2000-01-05",
  "isActive": true,
  "address": {
    "street": "First Avenue 1",
    "postCode": 39100,
    "city": "Bolzano",
    "countryCode": "IT"
  }
}
```

Property naming rules:
- Meaningful and camel-cased  
- Must start with a letter, underscore `_`, or dollar `$`

---

## Business Central JSON Data Types
- `JsonObject`
- `JsonArray`
- `JsonToken`
- `JsonValue`

### Example AL Code:
```al
var
  Payload: JsonObject;
begin
  Payload.Add('name', 'John Doe');
  Payload.Add('age', 30);
  Payload.Add('isActive', true);
end;
```

### Reading JSON:
```al
procedure GetData(Content: JsonObject)
var
  Result: JsonToken;
  Name: Text;
  Age: Integer;
begin
  if Content.SelectToken('name', Result) then
    Name := Result.AsValue().AsText();
  if Content.SelectToken('age', Result) then
    Age := Result.AsValue().AsInteger();
end;
```

## Authentication
### HTTP Header
`Authorization`

**Basic Authentication**: user/password or Web Access Key (Base64 encoded).  
**OAuth2**: authentication via Microsoft Entra / Azure AD.  

- **User impersonation** – interactive  
- **Service-to-Service (S2S)** – non-interactive using client ID and secret

## Batch requests

```
{
    "requests": [
        {
            "method": "post",
            "url": "telemetryEntries",
            "headers": {
                "Company": "7a2b5ab6-9fa5-ef11-8a6d-6045bdde5c59",
                "Content-Type": "application/json",
                "If-Match": "*"
            },
            "body": {
                "hubName": "UMBERTO",
                "deviceId": "test",
                "enqueuedDateTime": "2024-01-18T16:09:02.02Z",
                "importDateTime": "2024-01-18T16:10:00.657Z",
                "payload": "eyJpdGVtTm8iOiIwMTAzMCIsIm91dHB1dFF0eSI6NCwic2NyYXBRdHkiOjAsInNjcmFwQ29kZSI6MCwicHJvZE9yZGVyTm8iOiIyNDEwMTEwMjMiLCJsaW5lTm8iOjEwMDAwLCJzdGFydGluZ0RhdGVUaW1lIjoiMjAyNC0xMS0wNlQxNToxMjoxMi4zODZaIiwiZW5kaW5nRGF0ZVRpbWUiOiIyMDI0LTExLTA2VDE1OjEyOjEyLjM4NloiLCJzdG9wQ29kZSI6IiIsInByb2dyYW0iOiIiLCJzZXJpYWxObyI6IiIsImxvdE5vIjoiIiwib3BlcmF0aW9uTm8iOiIxMCIsImJhZGdlTm8iOiIwMDEiLCJzdGFwbGluZ05vIjoiIiwicmVhc29uQ29kZSI6Ik9VVFEifQ=="
            }
        },
        {
            "method": "post",
            "url": "telemetryEntries",
            "headers": {
                "Company": "7a2b5ab6-9fa5-ef11-8a6d-6045bdde5c59",
                "Content-Type": "application/json",
                "If-Match": "*"
            },
            "body": {
                "hubName": "UMBERTO",
                "deviceId": "test",
                "enqueuedDateTime": "2024-01-18T16:09:02.02Z",
                "importDateTime": "2024-01-18T16:10:00.657Z",
                "payload": "eyJpdGVtTm8iOiIwMTAzMCIsIm91dHB1dFF0eSI6NCwic2NyYXBRdHkiOjAsInNjcmFwQ29kZSI6MCwicHJvZE9yZGVyTm8iOiIyNDEwMTEwMjMiLCJsaW5lTm8iOjEwMDAwLCJzdGFydGluZ0RhdGVUaW1lIjoiMjAyNC0xMS0wNlQxNToxMjoxMi4zODZaIiwiZW5kaW5nRGF0ZVRpbWUiOiIyMDI0LTExLTA2VDE1OjEyOjEyLjM4NloiLCJzdG9wQ29kZSI6IiIsInByb2dyYW0iOiIiLCJzZXJpYWxObyI6IiIsImxvdE5vIjoiIiwib3BlcmF0aW9uTm8iOiIxMCIsImJhZGdlTm8iOiIwMDEiLCJzdGFwbGluZ05vIjoiIiwicmVhc29uQ29kZSI6Ik9VVFEifQ=="
            }
        }
    ]
}
```