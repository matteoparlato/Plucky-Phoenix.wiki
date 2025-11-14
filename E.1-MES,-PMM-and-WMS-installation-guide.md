# MES, PMM and WMS installation guide

## Requirements

### Power Apps
- Microsoft Entra User (device or full licence required).  
- Microsoft Power Apps (pass per app or Premium) and Microsoft Power Automate Free licenses.  
- Sufficient capacity to create at least **3 environments** (DEV, TEST, PROD).  
- Preexisting environments can be used if they are in **English language**.  

### Business Central (SaaS)
- Business Central (only last 2 major supported).   
- Microsoft Entra User (device or full licence required).  
- **Microsoft Entra app registration** (read more about app registration for Dynamics 365 Business Central).  
- Read more about creating device-licensed users.  
- Create a user for each warehouse employee in Business Central.  

> Add list of permission sets

### Business Central (OnPrem)
- Business Central (only last 2 major supported).  
- Business Central service with:
  - **Authentication**: NavUserPassword  
  - **API/OData services enabled** with a **trusted SSL certificate** (not self-signed)  
- User with:
  - “Business Central Password Authentication” password defined  
  - “Web Service Access Key” defined  
  - “Device Only User” license  
  - “Device” in Device list in Business Central  
- Create a user for each warehouse employee in Business Central.  

## Environment creation
Go to [https://admin.powerplatform.microsoft.com/environments/](https://admin.powerplatform.microsoft.com/environments/)  
Click on **“New”** to create a new environment.  

> [!WARNING]
> The default environment must **not** be used.

### Environment Creation
- Name of the environment (e.g., **PROD** or **DEV**)  
- Region of the environment  
- Type **Dev/Sandbox/Production**  
- Enable **Add a Dataverse data store?**  
- Language: **English (United States)**  
- Currency as of customer preference  
- Security group: **None** (grants access to all users)  
- Enable **Enable Dynamics 365 apps**  

Click **Next** to continue setup.  

## Environment Configuration
Open the newly created environment as soon as it reaches the **Ready** state.

1. Click on **Settings**.
2. Click on **Features** under the **Product** group.
3. Enable **Power Apps component framework for canvas apps**, then click **Save**.

## Solution installation
1. From **Power Apps**, select the environment created and configured.  
2. Go to **Solutions** then **Import solution**.  
3. Click **Browse** and select the `.zip` file containing the solution to import.  
4. Click **Next**, check environment and solution details, then click **Import**.  

### Import solutions
Import the solutions in the following order:
1. **Power Components (Core)**  
2. **Power * (Connector)**  
3. **Power * (Core)**  

## User configuration
1. From the **Access** panel in environment settings, click **Users**.
2. Click **Add User** to allow a new user access  
3. Or select an existing user then **Manage security roles**
4. Assign the following roles:
    - App Opener  
    - Basic User  
    - Environment Maker *(optional)*  
    - Power WMS User Security Role  

> [!NOTE]
> Permission propagation takes time. Log out and back in after changing permissions. Repeat for all users added to the environment.

## App Sharing
1. From the **Resources** panel in environment settings, click **Power Apps**.  
2. Select the app to share then click **Share**.  
3. Use the search box to define users allowed to use the app.  
4. Click **Share** to finalize.

## Connector Configuration
Go to [https://make.powerapps.com/](https://make.powerapps.com/)  
Open **Custom connectors** then edit **“Power WMS Connector”**.

### Connector Configuration – General (OnPrem)
#### OnPrem
##### General
Set:
- `Scheme`: HTTPS  
- `Host`: address where Business Central web services are published  
- `Base URL`: base endpoint for OData or API  

Edit **Host** and **Base URL** with the actual Business Central web service address.

#### Security
- Set **Authentication type** to `Basic authentication`.  
- Click the check mark to update connector changes.  

### SaaS
#### General
- Scheme: HTTPS  
- Host: `api.businesscentral.dynamics.com`  
- Base URL: `/v2.0/{tenantId}/{businessCentralEnvironmentName}/`

Replace `{tenantId}` and `{businessCentralEnvironmentName}` with actual values.

#### Security
- Authentication type: `OAuth 2.0`  
- Identity Provider: Azure Active Directory  
- Client ID: from app registration in Microsoft Entra  
- Client secret: from app registration in Microsoft Entra  
- Authorization URL: `https://login.microsoftonline.com`  
- Tenant ID: appropriate tenant ID  
- Resource URL: `https://api.businesscentral.dynamics.com/`  
- Enable on-behalf-of login: false  
- Scope: `Financials.ReadWrite.All`

Click the check mark to update connector changes.  

Copy the generated **Redirect URL** to the **Redirect URIs** in the Microsoft Entra app registration used by the connector.

## Recommendations
- Use the **Google Keyboard** as the default input method in Android for best performance and compatibility.