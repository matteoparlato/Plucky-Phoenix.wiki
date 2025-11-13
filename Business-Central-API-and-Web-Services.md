# API Web Services and Power Platform 2025
**Bolzano, 28 aprile 2025**  
**Matteo Parlato, Labs**

---

## Agenda
- Web Services  
- Power Platform  
- Dataverse  
- Power Apps  
- Power Automate  

---

## Web Services
Web services are typically created to interchange data between Business Central and external systems.  

**API – Application Programming Interface**:  
A set of rules that allows programs to talk to each other. The developer creates the API on the server and allows the client to talk to it.  

**REST – Representational State Transfer**:  
A software architecture style that guides the design and development of web services in a stateless way.  

---

## RESTful Architecture
**Client ⇄ Server (REST API Web Services) ⇄ DB**

Request → Response  

---

## Architecture of a RESTful API request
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

---

## Web Services in Business Central
- Used to interchange data between Business Central and external systems.  
- Includes built-in APIs with minimal setup.  
- You can create **custom APIs** using AL object types (API pages, queries, and codeunits).

---

## Types of Web Services in Business Central
- **OData** – the best way to REST  
- **API**  

---

## OData
An open protocol to allow creation and consumption of queryable, interoperable RESTful APIs.

### OData supports:
- REST-based data services over HTTP  
- CRUD operations on tabular data models  
- RPC-oriented applications via unbound actions  
- URIs to identify resources  
- EDM (Entity Data Model)

---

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

---

## Authentication
### HTTP Header
`Authorization`

**Basic Authentication**: user/password or Web Access Key (Base64 encoded).  
**OAuth2**: authentication via Microsoft Entra / Azure AD.  

- **User impersonation** – interactive  
- **Service-to-Service (S2S)** – non-interactive using client ID and secret  

---

## Useful Links
- [REST API Overview](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-restapi-overview)  
- [Postman](https://www.postman.com/downloads/)  
- [Sample Repo](https://github.com/matteoparlato/academy-2023-api)

---

## Power Platform
### Why “low code” is the new PRO code!

---

## Dataverse
### Power Apps
- WYSIWYG editor  
- Logic via **Power FX**, JS (PCF), C# (Plug-in/Custom Connector)  
- Mashup data from multiple sources via connectors  

---

## Power FX
[Docs](https://learn.microsoft.com/en-us/power-platform/power-fx/overview)

### Data Types
**Record**  
```fx
{ integerField: 0, stringField: "string" }
```

**Table**  
```fx
Table(
  { integerField: 0, stringField: "string1" },
  { integerField: 1, stringField: "string2" }
)
```

---

## Variables
[Docs](https://learn.microsoft.com/en-us/power-platform/power-fx/variables)

- **Global**: `Set(myGlobalVariable, "Hello World")`  
- **Context**:  
```fx
UpdateContext({ contextVariable1: 0, contextVariable2: true })
```
- **Collection**:  
```fx
ClearCollect(
  myCollection,
  { recordField1: 0, recordField2: true },
  { recordField1: 1, recordField2: false }
)
```

---

## Power FX: Tables vs Collections
- **Tables** → Read-only  
- **Collections** → Modifiable  

Example:
```fx
Set(myTable, Table({x:1}, {x:2}))
Collect(myCollection, {x:3})
```

---

## Common Power FX Functions
- **Data ops:** LookUp(), Filter(), Search(), Patch(), Update(), Delete(), Collect(), Clear(), ClearCollect(), Refresh()  
- **Screen ops:** Navigate(), Back()  
- **Variable ops:** Set(), UpdateContext(), With()  
- **Imperative ops:** If(), ForAll()

---

## Power Automate
- 200+ built-in connectors  
- Hybrid connectivity via On-Premises Data Gateway  
- Create **custom connectors**

### Triggers
- **Automated:** when an event occurs  
- **Scheduled:** time-based  
- **Manual:** triggered by user action

### Actions
Follow-up operations after triggers.
