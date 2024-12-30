# Error handling and debugging WIP
## Live monitor

The monitor in Power Apps is a powerful tool for debugging and optimizing applications. It allows you to observe in real-time all the actions performed by your app, including:

- Events (such as user actions, function calls, and calculations).
- Dataverse and API calls (queries, responses, execution times, and potential errors).
- Performance data

The monitor is located under the **Advanced tools** menu:

![image](https://github.com/user-attachments/assets/559f24b3-aff5-4eac-8973-553bdfc5fcf9)

### Events

![image](https://github.com/user-attachments/assets/a3c5ff29-ecf1-48d9-8187-22dee1ccc4bc)

![image](https://github.com/user-attachments/assets/c6897314-fe1e-461a-b747-8f863ba72ab6)

![image](https://github.com/user-attachments/assets/e9edae80-84fd-4f1e-886f-3674d1b99342)

![image](https://github.com/user-attachments/assets/4ffd62a5-9b4d-4d01-8888-d6a28fdcbb9a)

## Browser developer tools

![image](https://github.com/user-attachments/assets/be564a48-e750-48b7-ae71-fad218325849)

## IfError, IsError, IsBlankOrError

## App.OnError

`
Set(
    HttpErrorJSON,
    ParseJSON(FirstError.Details.HttpResponse)
);
Set(
    GlobalErrorDialogVisible,
    true
);
Set(
    ControlsDisabled,
    false
);
Set(
    GlobalErrorDialogDisplayProperties,
    {
        Action: FirstError.Source,
        Title: Coalesce(
            AppCaptions.ErrorActionTitle,
            "Error"
        ),
        Message: With(
            {HttpErrorJSONMessageTemp: Text(HttpErrorJSON.error.message)},
            If(
                !IsBlank(HttpErrorJSONMessageTemp),
                HttpErrorJSONMessageTemp,
                FirstError.Message
            )
        ),
        Warning: "",
        Image: Dummy,
        BackgroundImage: If(
            AppThemeScheme.DarkThemeScheme,
            Alert_Dark,
            Alert_Light
        ),
        SeparatorHeight: 2,
        SeparatorColor: AppThemeScheme.WarningColor,
        CancelVisible: false,
        OkVisible: true,
        CancelCaption: Coalesce(
            AppCaptions.Cancel,
            "Cancel"
        ),
        OkCaption: Coalesce(
            AppCaptions.Ok,
            "Ok"
        ),
        Fullscreen: false
    }
);
Set(
    GlobalErrorNotificationDialogDisplayProperties,
    {
        Type: 3,
        Message: With(
            {HttpErrorJSONMessageTemp: Text(HttpErrorJSON.error.message)},
            If(
                !IsBlank(HttpErrorJSONMessageTemp),
                HttpErrorJSONMessageTemp,
                FirstError.Message
            )
        ),
        Context: FirstError.Source,
        Dismissable: true,
        DismissIcon: Switch(
            true,
            FirstError.Source in [
                "DocumentLineSelectionScreen_PostDataEntryTrigger.OnSelect.DataEntry.Error",
                "DocumentLineSelectionScreen_PostDataEntryTrigger.OnSelect.PostSource.Warning",
                "DocumentLineSelectionScreen_PostDataEntryTrigger.OnSelect.PostSource.Error",
                "DocumentLineSelectionScreen_SaveAndPostDataEntryTrigger.OnSelect"
            ],
            Icon.ArrowRight,
            Icon.Cancel
        )
    }
)
`

## Debug published app

![image](https://github.com/user-attachments/assets/d4e27813-525e-41fd-8f75-4d471ab72645)

# FAQ

N/A

# Known issues

Monitor of published apps with PCF Controls might not work as expected. Use browser developer tools instead.