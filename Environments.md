# Environments

[📖 Power Platform environments overview](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview)

A Power Platform environment is a space to store, manage, and share organization's business data and logic. It also serves as a container to separate apps that might have different roles, security requirements, or target audiences.

It's possible to manage environments from [Power Platform admin center](https://admin.powerplatform.microsoft.com/).

![image](https://github.com/user-attachments/assets/6ed5f304-35f2-4ff2-94c7-36649471c9df)

### Types

[📖 Power Platform environment types](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview#power-platform-environment-types)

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

### Creation

[📖 Create and manage environments in the Power Platform admin center](https://learn.microsoft.com/en-us/power-platform/admin/create-environment#create-an-environment-in-the-power-platform-admin-center)

From Power Platform admin center > Manage > Environments, press the New button in order to start the environment creation process.

![image](https://github.com/user-attachments/assets/698076eb-40ac-440c-ae99-973b3a8027e1)

##### Creation checklist

- [ ] Check licences/capacity (pass) to assign to users/Dataverse environments.
- [ ] Check capacity (storage) availability to create required environments.
- [ ] Developer account correcly configured.
- [ ] ?

Set environment creation parameters as follows:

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

### Settings

[📖 Manage feature settings](https://learn.microsoft.com/en-us/power-platform/admin/settings-features)

Some environments settings can be found under Settings > Features

![image](https://github.com/user-attachments/assets/c0d9a9ba-7af9-4cab-acec-0c95780e26b5)

Features to enable:
* Block unmanaged customizations (for Pproduction environments only)
* Power Apps component framework for canvas apps
* Create new canvas apps and cloud flows in Dataverse solutions (ensure environment hygiene)

### Users & Security roles

It's possible to add users to the environment using the **Add user** button:

![image](https://github.com/user-attachments/assets/b9107d55-c020-4053-86bc-3984dfc30eae)

After specifying a user name or email it's required to add these minimum security roles:

* Basic User
* App Opener
* Environment Maker
> [!TIP]
> Environment Maker shouldn't be used but without it Web Player doesn't display the environment in the environment list. To check.

## Tenant settings

These settings are applied tenant-wide (all environments).

![image](https://github.com/user-attachments/assets/14f9d530-8c44-429e-ab4f-7cbc6e2bc4ec)

[📖 Control who can create and manage environments in Power Platform](https://learn.microsoft.com/en-us/power-platform/admin/control-environment-creation)

Set the following settings as follow:
* Production environment assignments: Only specific admins
* Developer environment assignments: Only specific admins
* Trial environment assignments: Only specific admins
* Catalog assignments: Only specific admins
* Add-on capacity assignments: Only specific admins

## Capacity and Licensing

[📖 Licensing overview for Microsoft Power Platform](https://learn.microsoft.com/en-us/power-platform/admin/pricing-billing-skus)

Capacity and Licensing refers to the resources that can be consumed from users within a Dataverse environment. These settings can be found under the Licensing menu > Capacity add-ons (Legacy).

![image](https://github.com/user-attachments/assets/0135fba0-4bb9-4cbb-8952-a19ffa6d2d70)

From the **Add-ons** it's possible to manage the assignments for each environment:

![image](https://github.com/user-attachments/assets/5de50aaa-db88-4e0f-a157-014f75783e8e)

If a customer has bought **Power Apps per app plan** you'll find app passes to assign to the selected environment. Assign other resources as requested.

# FAQ