# On-Premises Data Gateway WIP

## How to Install and Configure On-Premises Data Gateway

This document provides step-by-step instructions for installing the On-Premises Data Gateway, configuring it for Power Platform, and enabling functionality for Power Apps and custom connectors.

### 1. Server-Side Setup

#### Install On-Premises Data Gateway

1. [Check prerequisites and installation guide of the On-Premises Data Gateway](https://learn.microsoft.com/en-us/data-integration/gateway/service-gateway-install) .
1. Download the On-Premises Data Gateway installer from the [Microsoft website](https://go.microsoft.com/fwlink/?LinkId=2116849&clcid=0x409).
2. Run the installer and follow the on-screen instructions.

#### Log with a non administrator account

- Use a user account without the **Power Platform Adminitrator** role account to sign in.
- Register a new gateway on the computer.

![image](https://github.com/user-attachments/assets/89748e9b-b618-4059-b1bd-9086aded6b3d)

- Set gateway name and recovery credentials then click on Configure to complete the procedure. 

![image](https://github.com/user-attachments/assets/d6c7968a-f574-4c40-8ac6-5d92c08c43e9)

### 2. Configure Gateway in Power Platform

#### Verify Gateway Functionality

1. Navigate to **Power Platform Admin Center**.
2. Go to **Data (Preview)** under the administration panel.
3. Ensure the connection is active and functioning correctly by clicking on the refresh icon. The check should report **Online** status.

![image](https://github.com/user-attachments/assets/0109964c-2acc-4a1d-b31b-6be1473451c3)

4. Open the **Manage Users** section in the Gateway settings and share the gateway to individual users by assigning the **Admin Role**.

![image](https://github.com/user-attachments/assets/4d2291ae-46e1-4e70-a22d-657a351002e7)

![image](https://github.com/user-attachments/assets/12d618de-8747-4366-8694-287175a7c827)

### 3. Configure Custom Connector in Power Platform

#### Enable Connection via On-Premises Data Gateway

1. In the custom connector settings, enable the option **"Connect via On-Premises Data Gateway"**.

![image](https://github.com/user-attachments/assets/6d4a3e7a-52e0-437b-a8cd-3c831f82734a)

2. Save the changes using the **Update connection** button. 
#### Key Configuration Points

- **Host**: If using an IP address ensure it is configured for **HTTP** and **SSL** is disabled in the Business Central service configuration.
- **Security Settings**: Set authentication to **Basic Authentication**.

### 4. Set Up and Test in Power Apps

#### Steps to Enable Power Apps Functionality

1. Navigate to **Apps** and launch the published Power App.
2. **Sign in** (if required) and **Allow** the application to use the required connectors. **==The Power App will not function until the connection profile is manually updated with missing parameters. This is required due to a recent Power Platform change.==**
3. Navigate to **Connections** in Power Apps.
4. Locate and edit the connection profile created from the app.
5. Enter the following details:
    - **Username**.
    - **Password**.
    - **Data Gateway**.
6. Save the changes.
7. Relaunch the published Power App.
2. Verify that it is now functioning as expected.

### Additional Notes

- Always validate the configuration steps after each phase to avoid issues.
- Ensure all security settings comply with organizational policies and best practices.

# FAQ

**Q: A user is not seeing the On-Premises Data Gateway when creating a new connection. What should I do?**  
**A:** Remove the administrator role from the user, save the changes, then reassign the role. This can help refresh the user's permissions and resolve visibility issues.