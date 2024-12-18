This section describes “camel case” and “Pascal case” naming conventions. If you’re already familiar
with those terms, you can skip ahead.

### Camel case

You should use camel case for controls and variables. Camel case begins with a lowercase prefix,
removes all spaces from object or variable names, and capitalizes the first letter of each word after the
first. For example, a text input control might be named txtUserEmailAddress.

### Pascal case

You should use Pascal case for data sources. Pascal case is sometimes referred to as “upper camel case.”
Like camel case, it removes all spaces and capitalizes the first letter of words. However, unlike camel
case, Pascal case also capitalizes the first word. For example, a common data source in PowerApps is the
Microsoft Office 365 Users connector, which is named Office365Users in your code.



As you create objects in your PowerApps apps, it’s important to use consistent naming conventions for
screens, controls, and data sources. This approach will make your apps easier to maintain, can help
improve accessibility, and will make your code easier to read as those objects are referenced.

**Note:** As we were preparing this white paper, we found lots of variance in the naming conventions of
different organizations. One experienced maker renames her controls only if they’re referenced in
formulas. Several makers prefer different prefixes for their controls.

This is OK! The object naming conventions in this white paper are intended as guidelines, and
organizations are free to develop their own standards. The main point is to be consistent.

### Screen names

Screen names should reflect the purpose of the screen, so that it’s easier to navigate through complex
apps in PowerApps Studio.

What’s less obvious is that screen names are read aloud by screen readers, which are needed for users
who have vision accessibility needs. Therefore, **_it’s imperative that you use plain language to name
your screens, and that the names include spaces and no abbreviations_**. Also, _we recommend that you
end the name with the word “Screen,” so that the context is understood when the name is announced._

Here are some good examples:

- Home Screen
- Thrive Help Screen


Here are some bad examples:

- Home
- LoaderScreen
- EmpProfDetails
- Thrive Help

### Control names

All control names on the canvas should use camel case. They should begin with a three-character type
descriptor, followed by the purpose of the control. This approach helps identify the type of control and
makes it easier to build formulas and search.

Here’s a good example: lblUserName

The following table shows the abbreviations for common controls.

```
Control name Abbreviation
button btn
camera control cam
canvas can
card crd
```

```
collection col
combo box cmb
dates dte
drop down drp
form frm
gallery gal
group grp
header page shape hdr
html text htm
icon ico
image img
label lbl
page section shape sec
shapes (rectangle, circle, and so on) shp
table data tbl
text input txt
timer tim
```
Control names must be unique across an application. If a control is reused on multiple screens, the short
screen name should be suffixed at the end – for example, galBottomNavMenuHS, where “HS” stands
for “Home Screen.” This approach makes it easier to reference the control in formulas across screens.

Here are some bad examples:

- zipcode
- Next


As the following image shows, if you consistently name your controls, your app will be much cleaner in
the navigation view, and your code will be much cleaner too.

### Data source names

When you add a data source to your application, the name can’t be changed in the PowerApps app. The
name is inherited from the source connector or data entities that are derived from the connection.

Here are some examples:

- **Name inherited from the source connector:** The Office 365 Users connector is named
    Office365Users in your code.
- **Data entities derived from the connection:** A Microsoft SharePoint list that’s named **Employees**
    is returned from the SharePoint connector. Therefore, the name of the data source in your code
    is Employees. The same PowerApps app can also use **_the same SharePoint connector_** to access
    a SharePoint list that’s named Contractors. In this case, the name of the data source in the code
    is Contractors.

For more information about connectors and connections, see the Overview of canvas-app connectors
for PowerApps article.


_Standard action connectors_
In Standard action connectors that expose functions, such as LinkedIn, you’ll see that the data source
name and its operations use Pascal casing (that is, UpperUpperUpper). For example, the LinkedIn data
source is named LinkedIn and has an operation named ListCompanies.

_Custom connectors_
Custom connectors can be created by any maker in your environment. They’re used to connect to
custom application programming interfaces (APIs) such as third-party services or line-of-business APIs
that your IT department has created. Pascal casing is also recommended for the data source name and
its operations. Just be aware that the custom connector name and the way that it appears in PowerApps
can differ.

For example, here’s a custom connector named **MS Auction Item Bid API**.

But when you create a connection from this connector and add it to your PowerApps app as a data
source, it appears as **AuctionItemBidAPI**.

To discover the reason, you can look inside the OpenAPI file. There, you’ll see a title attribute that
contains the text Auction Item Bid API.

PowerApps removes all the spaces from this attribute value and uses it as the name of your data source.
We recommend that you change the value of this attribute to a Pascal-cased name such as
AuctionItemBidAPI and use it as the name of your custom connection. In that way, there will be no
confusion. Change this value before you import the OpenAPI file to create the custom connector.

**Note:** If you use the **Create from blank** option instead of importing an existing OpenAPI file, PowerApps
will prompt you for the custom connector name. This name will be used both as the name of the custom


connector and as the value of the title attribute inside the OpenAPI file. Once again, if you just use a
Pascal-cased name such as AuctionItemBidAPI, you’ll be fine.

_Excel DataTables_
PowerApps uses DataTables in Microsoft Excel to connect to data in Excel worksheets. Keep these points
in mind when you create Excel documents as data sources:

- Give your DataTables descriptive names. You’ll see the name in the PowerApps app when you
    write the code to connect to it.
- Use one DataTable per worksheet.
- Give the same name to the DataTable and worksheet.
- Use descriptive column names in the DataTables.
- Use Pascal casing. Each word of the DataTable name should begin with a capital letter (for
    example, EmployeeLeaveRequests).