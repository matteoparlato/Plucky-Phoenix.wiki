# MES, PMM and WMS installation guide

## Requirements

### Power Apps
Microsoft Power Apps:
- Microsoft Entra User (device or full licence required).  
- Microsoft Power Apps (pass per app or Premium) and Microsoft Power Automate Free licenses.  
- Sufficient capacity to create at least **3 environments** (DEV, TEST, PROD).  
- Preexisting environments can be used if they are in **English language**.  

### Business Central (SaaS)
Microsoft Dynamics 365 Business Central (SaaS): 
- Business Central (only last 2 major supported).   
- Microsoft Entra User (device or full licence required).  
- **Microsoft Entra app registration** (read more about app registration for Dynamics 365 Business Central).  
- Read more about creating device-licensed users.  
- Create a user for each warehouse employee in Business Central.  
- The EOS app **“Power WMS”** must be installed and have an active subscription.  

### Business Central (SaaS) Requirements – Users
Assign the following permission sets to users who will run Power WMS.

---

## Business Central (OnPrem) Requirements
Microsoft Dynamics 365 Business Central (OnPrem):  
- Business Central version **23 or later**.  
- Business Central service with:
  - **Authentication**: NavUserPassword  
  - **API/OData services enabled** with a **trusted SSL certificate** (not self-signed)  
- User with:
  - “Business Central Password Authentication” password defined  
  - “Web Service Access Key” defined  
  - “Device Only User” license  
  - “Device” in Device list in Business Central  
- Create a user for each warehouse employee in Business Central.  
- The EOS app **“Power WMS”** must be installed and have an active subscription.  

---

## Business Central (OnPrem) Requirements – Service
*(Configuration of Business Central service parameters as required for OnPrem setups.)*

<img width="1554" height="529" alt="image" src="https://github.com/user-attachments/assets/cf37c497-3e3e-468b-a275-b7e38bd70923" />

<img width="1554" height="763" alt="image" src="https://github.com/user-attachments/assets/d80b2ee7-cd2e-409e-961d-fcd5bfe87c78" />


## Environment Creation
Go to [https://admin.powerplatform.microsoft.com/environments/](https://admin.powerplatform.microsoft.com/environments/)  
Click on **“New”** to create a new environment.  
> The default environment must **not** be used.

<img width="1584" height="768" alt="image" src="https://github.com/user-attachments/assets/b0d7fd06-5b1c-441f-9498-655742549630" />

### Environment Creation – Step 1
Specify:
- Name of the new environment (e.g., **PROD** or **DEV**)  
- Region where the environment will be created  
- Type: **Production**  
- Enable **“Add a Dataverse data store?”**  
Then click **Next**.

---

### Environment Creation – Step 2
Specify:
- Language: **English (United States)**  
- Currency to use  
- Security group: **None** (grants access to all users)  
- Enable **“Enable Dynamics 365 apps”**  
Click **Next** to continue setup.  

---

## Environment Configuration
Open the newly created environment as soon as it reaches the **Ready** state.

---

### Step 1
Click on **Settings**.

### Step 2
Click on **Features** under the **Product** group.

### Step 3
Enable **“Power Apps component framework for canvas apps”**, then click **Save**.

---

## Solution Installation
1. From **Power Apps**, select the environment created and configured.  
2. Go to **Solutions → Import solution**.  
3. Click **Browse** and select the `.zip` file containing the solution to import.  
4. Click **Next**, check environment and solution details, then click **Import**.  

### Import solutions in this order:
1. **Power Components (Core)**  
2. **Power WMS (Connector)**  
3. **Power WMS (Core)**  

---

## User Configuration
From the **Access** panel in environment settings, click **Users**.

### Add or Manage Users
- Click **Add User** to allow a new user access  
- Or select an existing user → **Manage security roles**

### Assign Roles
Assign the following roles:
- `App Opener`  
- `Basic User`  
- `Environment Maker` *(optional)*  
- `Power WMS User Security Role`  

> Permission propagation takes time.  
> Log out and back in after changing permissions.  
> Repeat for all users added to the environment.

---

## App Sharing
1. From the **Resources** panel, click **Power Apps**.  
2. Select the app to share → click **Share**.  
3. Use the search box to define users allowed to use the app.  
4. Click **Share** to finalize.

---

## Connector Configuration
Go to [https://make.powerapps.com/](https://make.powerapps.com/)  
Open **Custom connectors** → edit **“Power WMS Connector”**.

---

### Connector Configuration – General (OnPrem)
Set:
- `Scheme` → HTTPS  
- `Host` → address where Business Central web services are published  
- `Base URL` → base endpoint for OData or API  

Edit “Host” and “Base URL” with the actual Business Central web service address.

---

### Connector Configuration – Security (OnPrem)
- Set **Authentication type** to `Basic authentication`.  
- Click the check mark to update connector changes.  

---

### Connector Configuration – General (SaaS)
Set:
- `Scheme`: HTTPS  
- `Host`: `api.businesscentral.dynamics.com`  
- `Base URL`: `/v2.0/{tenantId}/{businessCentralEnvironmentName}/`

Replace `{tenantId}` and `{businessCentralEnvironmentName}` with actual values.

---

### Connector Configuration – Security (SaaS)
Set:
- **Authentication type**: `OAuth 2.0`  
- **Identity Provider**: Azure Active Directory  
- **Client ID**: from app registration in Microsoft Entra  
- **Client secret**: from app registration in Microsoft Entra  
- **Authorization URL**: `https://login.microsoftonline.com`  
- **Tenant ID**: appropriate tenant ID  
- **Resource URL**: `https://api.businesscentral.dynamics.com/`  
- **Enable on-behalf-of login**: false  
- **Scope**: `Financials.ReadWrite.All`

Click the check mark to update connector changes.  

---

### Connector Configuration – Redirect URL
Copy the generated **Redirect URL** to the **Redirect URIs** in the Microsoft Entra app registration used by the connector.

---

## Power Apps for PCs and Mobile Devices

### Notes for Android Devices
- Use the **Google Keyboard** as the default input method for best performance and compatibility.