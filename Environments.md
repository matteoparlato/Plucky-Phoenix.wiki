A Power Platform environment is a space to store, manage, and share organization's business data and logic. It also serves as a container to separate apps that might have different roles, security requirements, or target audiences.

## Environments

It's possible to manage environments from [Power Platform admin center](https://admin.powerplatform.microsoft.com/)

![image](https://github.com/user-attachments/assets/ba1f9c45-dabe-415c-9b1a-2c9166eab9e1)

### Types

#### Default
Each tenant has a default environment that's created automatically. All licensed users have the environment maker role. This environment should not be used at all. Use a **Production**, **Sandbox** or **Development** environment types instead.

> [!TIP]
> Test with CDX a way to limit as possible the use of the default environment to end users in order to mantain hygiene. Microsoft recommends the usage of CoE (Center of Exellence) but it's a PITA.

#### Production
This is intended to be used for permanent work in an organization. It can be created and owned by an administrator or anyone with a Power Apps license. Production environments can be named as follows:
* PROD
* PROD_LANGUAGECODE (ENU, ITA, DEU)
* PROD_COMPANYNAME (PROD_Cronus)

#### Sandbox
These are nonproduction environments, which offer features like copy and reset. Sandbox environments are used for development and testing, separate from production. Sandbox environments can be named as follows:
* DEV
* DEV_LANGUAGECODE (ENU, ITA, DEU)
* DEV_COMPANYNAME (DEV_Cronus)

#### Trial
Trial environments are intended to support short-term testing needs and are automatically cleaned up after a short period of time. They expire after 30 days and are limited to one per user.

#### Developer
Developer environments are created by users who have the Developer Plan license. **System administrator** role is required in order for the users to use the environment.
> [!WARNING]  
> Developer environments should not be used since they're not persistent. If a developer environment isn't actively used it will be marked for removal.

### Strategy

Create one environment for each Business Central database, for instance, 1 PROD BC Database -> 1 Dataverse environment (apps must be developed with multicompany in mind).

This strategy doesn't work correctly when using Business Central standard CDS/Dataverse/Virtual tables connector since it hardlink a Dataverse environment to a specific company in Business Central. In this case creating per company Dataverse environments is recommended. For this scenario additional capacity (storage) might be required.

### Creation checklist

- [ ] Check licences/capacity (pass) to assign to users/Dataverse environments.
- [ ] Check capacity (storage) availability to create required environments.
- [ ] Developer account correcly configured.
- [ ] ?

### Creation

From Power Platform admin center > Manage > Environments, press the New button in order to start the environment creation process.

* Name: the name of the environment (use the naming convention defined before)
* Make this a Managed Environment: No
* Group: None
* Region: The nearest location
* Get new features early: No
* Type: Production, Sandbox or Developer
* Purpose: Describe the environment's purpose
* Adda Dataverse data store?: Yes
* Pay-as-you-go with Azure?: No
* Language: English (United States)
> [!CAUTION]
> **ALWAYS** create an environment using **English (United States)** since standard Dataverse tables are language sensitive.
* Currency: The desired currency
* Security group: None
> [!WARNING]  
> Security groups should not be used since some Dataverse features are broken or doesn't work as intended when using security groups.
* URL: None
* Enable Dynamics 365 apps?: Yes
* Deploy sample apps and data?: No

![image](https://github.com/user-attachments/assets/3a5ce246-f5b3-49f2-a50f-5afefe4e1ec5)

![image](https://github.com/user-attachments/assets/c8560fff-6c61-4423-9cec-8a16afabc439)

### Settings

Some environments settings can be found under Settings > Features

![image](https://github.com/user-attachments/assets/c0d9a9ba-7af9-4cab-acec-0c95780e26b5)

Features to enable:
* Block unmanaged customizations (for Pproduction environments only)
* Power Apps component framework for canvas apps
* Create new canvas apps and cloud flows in Dataverse solutions (ensure environment hygiene)

### Users

### Teams

### Security roles

## Tenant settings

#### Production environment assignments

## Capacity

