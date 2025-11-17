# EOS Power Components Core

## ActionDialogComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/a8a4cbd7-87f6-4936-882d-b19a6c329c4e" />

```powerfx
ComponentDefinitions:
  ActionDialogComponent:
    CustomProperties:
      Action:
        PropertyKind: Output
        DisplayName: Action
        Description: Action
        DataType: Text
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        DataType: Record
        Default: |-
          ={
              Action: "",
              Title: "",
              Message: "",
              Warning: "",
              Image: SampleImage,
              BackgroundImage: SampleImage,
              SeparatorHeight: 2,
              SeparatorColor: Color.Gainsboro,
              CancelVisible: true,
              OkVisible: true,
              CancelCaption: "",
              OkCaption: "",
              Fullscreen: false
          }
      OnCancelBehaviour:
        PropertyKind: Event
        DisplayName: OnCancelBehaviour
        Description: OnCancelBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - Result:
              Description: Result
              DataType: Boolean
              Default: =true
      OnOkBehaviour:
        PropertyKind: Event
        DisplayName: OnOkBehaviour
        Description: OnOkBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - Result:
              Description: Result
              DataType: Boolean
              Default: =true
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## ActionGalleryDialogComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/28ed6cc9-2af7-4b49-a263-da7f1b2844bd" />

```powerfx
ComponentDefinitions:
  ActionGalleryDialogComponent:
    CustomProperties:
      Action:
        PropertyKind: Output
        DisplayName: Action
        Description: Action
        DataType: Text
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        DataType: Record
        Default: |-
          ={
              Action: "",
              Title: "",
              SeparatorHeight: 2,
              SeparatorColor: Color.Gainsboro,
              CancelVisible: true,
              OkVisible: true,
              CancelCaption: "",
              OkCaption: "",
              SearchPlaceholderCaption: "",
              Fullscreen: false
          }
      OnCancelBehaviour:
        PropertyKind: Event
        DisplayName: OnCancelBehaviour
        Description: OnCancelBehaviour
        ReturnType: Boolean
        Default: =true
      OnOkBehaviour:
        PropertyKind: Event
        DisplayName: OnOkBehaviour
        Description: OnOkBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - SelectedRecord:
              Description: SelectedRecord
              DataType: Record
              Default: |-
                ={
                    '@odata.etag': "",
                    code: "CODE_1",
                    description: "Description 1",
                    field1: "",
                    field2: "",
                    field3: "",
                    field4: "",
                    field5: "",
                    systemId: ""
                }
      RecordSet:
        PropertyKind: Input
        DisplayName: RecordSet
        Description: RecordSet
        DataType: Table
        Default: |-
          =Table(
              {
                  '@odata.etag': "",
                  code: "CODE_1",
                  description: "Description 1",
                  field1: "",
                  field2: "",
                  field3: "",
                  field4: "",
                  field5: "",
                  systemId: ""
              },
              {
                  '@odata.etag': "",
                  code: "CODE_2",
                  description: "Description 2",
                  field1: "",
                  field2: "",
                  field3: "",
                  field4: "",
                  field5: "",
                  systemId: ""
              },
              {
                  '@odata.etag': "",
                  code: "CODE_3",
                  description: "Description 3",
                  field1: "",
                  field2: "",
                  field3: "",
                  field4: "",
                  field5: "",
                  systemId: ""
              }
          )
      SetFocusAction:
        PropertyKind: Action
        DisplayName: SetFocusAction
        Description: SetFocusAction
        ReturnType: Boolean
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## ActionFieldsEditorGalleryDialogComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/c9808877-02b6-45a0-9031-894b9dc76684" />

```powerfx
ComponentDefinitions:
  ActionFieldsEditorGalleryDialogComponent:
    CustomProperties:
      Action:
        PropertyKind: Output
        DisplayName: Action
        Description: Action
        DataType: Text
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        DataType: Record
        Default: |-
          ={
              Action: "",
              Title: "",
              SeparatorHeight: 2,
              SeparatorColor: Color.Gainsboro,
              CancelVisible: true,
              OkVisible: true,
              CancelCaption: "",
              OkCaption: "",
              Fullscreen: false,
              WrapCount: 1
          }
      OnCancelBehaviour:
        PropertyKind: Event
        DisplayName: OnCancelBehaviour
        Description: OnCancelBehaviour
        ReturnType: Boolean
        Default: =true
      OnEditFieldBehaviour:
        PropertyKind: Event
        DisplayName: OnEditFieldBehaviour
        Description: OnEditFieldBehaviour
        ReturnType: Record
        Default: |-
          ={SampleStringField: "SampleText", SampleNumberField: 10, SampleBooleanField: true}
        Parameters:
          - SelectedRecord:
              Description: SelectedRecord
              DataType: Record
              Default: |-
                ={
                    caption: "FIELD1",
                    value: "FIELD1",
                    context: "FIELD1",
                    mandatory: true,
                    editable: true
                }
      OnOkBehaviour:
        PropertyKind: Event
        DisplayName: OnOkBehaviour
        Description: OnOkBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - SelectedRecord:
              Description: SelectedRecord
              DataType: Record
              Default: |-
                ={
                    caption: "FIELD1",
                    value: "FIELD1",
                    context: "FIELD1",
                    mandatory: true,
                    editable: true
                }
      RecordSet:
        PropertyKind: Input
        DisplayName: RecordSet
        Description: RecordSet
        DataType: Table
        Default: |-
          =Table(
              {
                  caption: "FIELD1",
                  value: "FIELD1",
                  context: "FIELD1",
                  mandatory: true,
                  editable: true
              },
              {
                  caption: "FIELD2",
                  value: "FIELD2",
                  context: "FIELD2",
                  mandatory: false,
                  editable: false
              }
          )
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## ActionRadioDialogComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/121a97b5-8481-40d9-a45a-c7d3c6d4afda" />

```powerfx
ComponentDefinitions:
  ActionRadioDialogComponent:
    CustomProperties:
      Action:
        PropertyKind: Output
        DisplayName: Action
        Description: Action
        DataType: Text
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        DataType: Record
        Default: |-
          ={
              Action: "",
              Title: "",
              SeparatorHeight: 2,
              SeparatorColor: Color.Gainsboro,
              CancelVisible: true,
              OkVisible: true,
              CancelCaption: "",
              OkCaption: "",
              Fullscreen: false,
              DefaultValue: "Action 1",
              AllowDefaultValueSelected: false
          }
      OnCancelBehaviour:
        PropertyKind: Event
        DisplayName: OnCancelBehaviour
        Description: OnCancelBehaviour
        ReturnType: Boolean
        Default: =true
      OnOkBehaviour:
        PropertyKind: Event
        DisplayName: OnOkBehaviour
        Description: OnOkBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - SelectedRecord:
              Description: SelectedRecord
              DataType: Record
              Default: |-
                ={
                    value: "",
                    valueAsInt: 0
                }
      RecordSet:
        PropertyKind: Input
        DisplayName: RecordSet
        Description: RecordSet
        DataType: Table
        Default: |-
          =Table(
              {
                  value: "Action 0",
                  valueAsInt: 0
              },
              {
                  value: "Action 1",
                  valueAsInt: 1
              },
              {
                  value: "Action 2",
                  valueAsInt: 2
              }
          )
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## BarcodeDialogComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/429c4acd-ab8d-4b69-b312-40d845e0b11b" />

```powerfx
ComponentDefinitions:
  BarcodeDialogComponent:
    CustomProperties:
      Action:
        PropertyKind: Output
        DisplayName: Action
        Description: Action
        DataType: Text
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        DataType: Record
        Default: |-
          ={
              Action: "",
              Title: "",
              BackgroundImage: SampleImage,
              SeparatorHeight: 2,
              SeparatorColor: Color.Gainsboro,
              CancelVisible: true,
              OkVisible: true,
              NFCVisible: true,
              CancelCaption: "",
              OkCaption: "",
              NFCCaption: "",
              Fullscreen: false
          }
      OnCancelBehaviour:
        PropertyKind: Event
        DisplayName: OnCancelBehaviour
        Description: OnCancelBehaviour
        ReturnType: Boolean
        Default: =true
      OnNFCBehaviour:
        PropertyKind: Event
        DisplayName: OnNFCBehaviour
        Description: OnNFCBehaviour
        ReturnType: Boolean
        Default: =true
      OnOkBehaviour:
        PropertyKind: Event
        DisplayName: OnOkBehaviour
        Description: OnOkBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - Text:
              Description: Text
              DataType: Text
              Default: ="Text"
      OnTextChangeBehaviour:
        PropertyKind: Event
        DisplayName: OnTextChangeBehaviour
        Description: OnTextChangeBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - Text:
              Description: Text
              DataType: Text
              Default: ="Text"
      SetFocusAction:
        PropertyKind: Action
        DisplayName: SetFocusAction
        Description: SetFocusAction
        ReturnType: Boolean
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## AddPicturesDialogComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/348ff6af-85e9-4797-b482-38dd5bcaf321" />

```powerfx
ComponentDefinitions:
  AddPicturesDialogComponent:
    CustomProperties:
      Action:
        PropertyKind: Output
        DisplayName: Action
        Description: Action
        DataType: Text
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        DataType: Record
        Default: |-
          ={
              Action: "",
              Title: "",
              SeparatorHeight: 2,
              SeparatorColor: Color.Gainsboro,
              CancelVisible: true,
              OkVisible: true,
              CancelCaption: "",
              OkCaption: "",
              PlaceholderText: "",
              Fullscreen: false
          }
      OnAddBehaviour:
        PropertyKind: Event
        DisplayName: OnAddBehaviour
        Description: OnAddBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - ImageName:
              Description: ImageName
              DataType: Text
              Default: ="Text"
          - ImageContent:
              Description: ImageContent
              DataType: Image
              Default: =SampleImage
      OnCancelBehaviour:
        PropertyKind: Event
        DisplayName: OnCancelBehaviour
        Description: OnCancelBehaviour
        ReturnType: Boolean
        Default: =true
      OnDeleteBehaviour:
        PropertyKind: Event
        DisplayName: OnDeleteBehaviour
        Description: OnDeleteBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - SelectedRecord:
              Description: SelectedRecord
              DataType: Record
              Default: |-
                ={
                    ImageName: "",
                    ImageContent: SampleImage
                }
      OnOkBehaviour:
        PropertyKind: Event
        DisplayName: OnOkBehaviour
        Description: OnOkBehaviour
        ReturnType: Boolean
        Default: =true
      RecordSet:
        PropertyKind: Input
        DisplayName: RecordSet
        Description: RecordSet
        DataType: Table
        Default: |-
          =Table(
              {
                  ImageName: "",
                  ImageContent: SampleImage
              }
          )
      SetProgressAction:
        PropertyKind: Action
        DisplayName: SetProgressAction
        Description: SetProgressAction
        ReturnType: Boolean
        Parameters:
          - Running:
              Description: Running
              DataType: Boolean
              Default: =true
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## InputDialogComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/94b4a2e9-9cb5-44b6-9b04-fe56d09dac96" />

```powerfx
ComponentDefinitions:
  InputDialogComponent:
    CustomProperties:
      Action:
        PropertyKind: Output
        DisplayName: Action
        Description: Action
        DataType: Text
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        RaiseOnReset: true
        DataType: Record
        Default: |-
          ={
              Action: "",
              Title: "",
              SeparatorHeight: 2,
              SeparatorColor: Color.Gainsboro,
              CancelVisible: true,
              OkVisible: true,
              CancelCaption: "",
              OkCaption: "",
              Fullscreen: false,
              PropertyType: 0,
              PreviousValueCaption: "",
              NewValueCaption: "",
              PreviousValueVisible: true,
              NewValueCaptionVisible: true,
              AllowScan: true
          }
      OnCancelBehaviour:
        PropertyKind: Event
        DisplayName: OnCancelBehaviour
        Description: OnCancelBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - Result:
              Description: Result
              DataType: Boolean
              Default: =true
      OnOkBehaviour:
        PropertyKind: Event
        DisplayName: OnOkBehaviour
        Description: A custom property
        ReturnType: Boolean
        Default: =true
        Parameters:
          - Result:
              Description: Result
              DataType: Boolean
              Default: =true
          - SelectedRecord:
              Description: SelectedRecord
              DataType: Record
              Default: |-
                ={
                    code: "",
                    description: ""
                }
          - xRecord:
              Description: xRecord
              DataType: Record
              Default: |-
                ={
                    code: "",
                    description: "",
                    context: ""
                }
      RecordSet:
        PropertyKind: Input
        DisplayName: RecordSet
        Description: RecordSet
        RaiseOnReset: true
        DataType: Table
        Default: |-
          =Table(
              {
                  code: "",
                  description: ""
              }
          )
      SetFocusAction:
        PropertyKind: Action
        DisplayName: SetFocusAction
        Description: SetFocusAction
        ReturnType: None
      SetValue2:
        PropertyKind: Action
        DisplayName: SetValue2
        Description: SetValue2
        ReturnType: None
        Parameters:
          - Parameter:
              Description: Parameter
              DataType: Text
              Default: ="Text"
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
      xRecord:
        PropertyKind: Input
        DisplayName: xRecord
        Description: xRecord
        RaiseOnReset: true
        DataType: Record
        Default: |-
          ={
              code: "",
              description: "",
              context: ""
          }
```

## NavigationComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/fd6ea4ed-4232-4327-8d19-9fc4ae03623f" />

```powerfx
ComponentDefinitions:
  NavigationComponent:
    CustomProperties:
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        DataType: Record
        Default: |-
          ={
              Fullscreen: false,
              UseThemeForegroundColor: false
          }
      OnEmptyAreaSelectedEvent:
        PropertyKind: Event
        DisplayName: OnEmptyAreaSelectedEvent
        Description: OnEmptyAreaSelectedEvent
        ReturnType: Boolean
        Default: =true
      OnRecordSelectedEvent:
        PropertyKind: Event
        DisplayName: OnRecordSelectedEvent
        Description: OnRecordSelectedEvent
        ReturnType: Boolean
        Default: =true
        Parameters:
          - SelectedRecordId:
              Description: SelectedRecordId
              DataType: Text
              Default: ="Text"
          - SelectedParentRecordId:
              Description: SelectedParentRecordId
              DataType: Text
              Default: ="Text"
      RecordSet:
        PropertyKind: Input
        DisplayName: RecordSet
        Description: RecordSet
        DataType: Table
        Default: |-
          =Table(
              {
                  Id: "1",
                  Value: "Action 1",
                  Icon: SampleImage,
                  Sensitivity: 0,
                  SensitivityValue: "",
                  Enabled: true,
                  HasSubItems: true,
                  SubItems: Table(
                      {
                          Id: "1.1",
                          ParentId: "1",
                          Value: "Action 1.1",
                          Enabled: true,
                          Sensitivity: 0,
                          SensitivityValue: "1"
                      }
                  )
              },
              {
                  Id: "2",
                  Value: "Action 2",
                  Icon: SampleImage,
                  Sensitivity: 0,
                  SensitivityValue: "",
                  Enabled: true,
                  HasSubItems: true,
                  SubItems: Table(
                      {
                          Id: "2.1",
                          ParentId: "1",
                          Value: "About 2.1",
                          Enabled: true,
                          Sensitivity: 0,
                          SensitivityValue: ""
                      }
                  )
              },
              {
                  Id: "3",
                  Value: "Action 3",
                  Icon: SampleImage,
                  Sensitivity: 0,
                  SensitivityValue: "",
                  Enabled: true,
                  HasSubItems: false,
                  SubItems: Table()
              }
          )
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## Base64ViewerComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/85b7360e-2db6-4249-a370-e18188b35317" />

```powerfx
ComponentDefinitions:
  Base64ViewerComponent:
    CustomProperties:
      IsMediaLoading:
        PropertyKind: Input
        DisplayName: IsMediaLoading
        Description: IsMediaLoading
        DataType: Boolean
        Default: =false
      Media:
        PropertyKind: Input
        DisplayName: Media
        Description: Media
        DataType: Record
        Default: |-
          ={
              '@odata.etag': "",
              entryNo: 0,
              sourceType: 0,
              sourceSystemId: "",
              requireContent: false,
              name: "",
              extension: "",
              attachmentID: "",
              base64Content: "",
              attachmentUrl: ""
          }
      MediaNotSupportedCaption:
        PropertyKind: Input
        DisplayName: MediaNotSupportedCaption
        Description: MediaNotSupportedCaption
        DataType: Text
        Default: ="Testo"
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## ContextMenuComponent

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/e0354987-c935-44c2-a621-fe2ebac61cfe" />

```powerfx
ComponentDefinitions:
  ContextMenuComponent:
    CustomProperties:
      Context:
        PropertyKind: Input
        DisplayName: Context
        Description: Context
        DataType: Text
        Default: ="Testo"
      MenuWidth:
        PropertyKind: Input
        DisplayName: MenuWidth
        Description: MenuWidth
        DataType: Number
        Default: =250
      MenuX:
        PropertyKind: Input
        DisplayName: MenuX
        Description: MenuX
        DataType: Number
        Default: =0
      MenuY:
        PropertyKind: Input
        DisplayName: MenuY
        Description: MenuY
        DataType: Number
        Default: =0
      OnRecordSelected:
        PropertyKind: Event
        DisplayName: OnRecordSelected
        Description: OnRecordSelected
        ReturnType: Boolean
        Default: =true
        Parameters:
          - SelectedRecord:
              Description: SelectedRecord
              DataType: Record
              Default: |-
                ={
                    Action: "",
                    ActionName: "",
                    ActionEnabled: true
                }
      OnSelectEmptyAreaArea:
        PropertyKind: Event
        DisplayName: OnSelectEmptyAreaArea
        Description: OnSelectEmptyAreaArea
        ReturnType: Boolean
        Default: =true
      RecordSet:
        PropertyKind: Input
        DisplayName: RecordSet
        Description: RecordSet
        DataType: Table
        Default: |-
          =Table(
              {
                  Action: "Action",
                  ActionName: "ActionName",
                  ActionEnabled: true
              }
          )
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## FieldsViewerComponent

<img width="820" height="462" alt="image" src="https://github.com/user-attachments/assets/0966ed74-a4b0-48ce-ae91-7e2553d6dd88" />

```powerfx
ComponentDefinitions:
  FieldsViewerComponent:
    CustomProperties:
      DisplayMode:
        PropertyKind: Input
        DisplayName: DisplayMode
        Description: DisplayMode
        DataType: Text
        Default: =DisplayMode.Edit
      OnDrillDownFieldEvent:
        PropertyKind: Event
        DisplayName: OnDrillDownFieldEvent
        Description: OnDrillDownFieldEvent
        ReturnType: Boolean
        Default: =true
        Parameters:
          - SelectedRecord:
              Description: SelectedRecord
              DataType: Record
              Default: |-
                ={caption:"", value:"", context: "", drillDown: false}
      RecordSet:
        PropertyKind: Input
        DisplayName: RecordSet
        Description: RecordSet
        DataType: Table
        Default: |-
          =Table({caption:"", value:"", context: "", drillDown: false})
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
      WrapCount:
        PropertyKind: Input
        DisplayName: WrapCount
        Description: WrapCount
        DataType: Number
        Default: =100
```

## FieldsEditorComponent

<img width="820" height="462" alt="image" src="https://github.com/user-attachments/assets/0d1971f7-79b3-4089-aa61-8efbf95450b3" />

```powerfx
ComponentDefinitions:
  FieldsEditorComponent:
    CustomProperties:
      DisplayMode:
        PropertyKind: Input
        DisplayName: DisplayMode
        Description: DisplayMode
        DataType: Text
        Default: =DisplayMode.Edit
      OnEditFieldBehaviour:
        PropertyKind: Event
        DisplayName: OnEditFieldBehaviour
        Description: OnEditFieldBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - SelectedRecord:
              Description: SelectedRecord
              DataType: Record
              Default: |-
                ={caption:"", value:"", context: ""}
      RecordSet:
        PropertyKind: Input
        DisplayName: RecordSet
        Description: RecordSet
        DataType: Table
        Default: |-
          =Table(
              {
                  caption: "FIELD1",
                  value: "FIELD1",
                  context: "FIELD1",
                  mandatory: true,
                  editable: true
              },
              {
                  caption: "FIELD2",
                  value: "FIELD2",
                  context: "FIELD2",
                  mandatory: false,
                  editable: false
              }
          )
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
      WrapCount:
        PropertyKind: Input
        DisplayName: WrapCount
        Description: WrapCount
        DataType: Number
        Default: =100
```

## SearchBarComponent

<img width="640" height="60" alt="image" src="https://github.com/user-attachments/assets/37a837fe-f343-428e-ab34-1a4ae4b7c57d" />

```powerfx
ComponentDefinitions:
  SearchBarComponent:
    CustomProperties:
      Action2Color:
        PropertyKind: Input
        DisplayName: Action2Color
        Description: Action2Color
        DataType: Color
        Default: =RGBA(255, 255, 255, 1)
      Action2Icon:
        PropertyKind: Input
        DisplayName: Action2Icon
        Description: Action2Icon
        DataType: Image
        Default: =Icon.More
      Action2Visible:
        PropertyKind: Input
        DisplayName: Action2Visible
        Description: Action2Visible
        DataType: Boolean
        Default: =false
      ActionColor:
        PropertyKind: Input
        DisplayName: ActionColor
        Description: ActionColor
        DataType: Color
        Default: =RGBA(255, 255, 255, 1)
      ActionIcon:
        PropertyKind: Input
        DisplayName: ActionIcon
        Description: ActionIcon
        DataType: Image
        Default: =Icon.More
      ActionVisible:
        PropertyKind: Input
        DisplayName: ActionVisible
        Description: ActionVisible
        DataType: Boolean
        Default: =true
      DefaultSearchKeyword:
        PropertyKind: Input
        DisplayName: DefaultSearchKeyword
        Description: DefaultSearchKeyword
        DataType: Text
        Default: =""
      DisplayMode:
        PropertyKind: Input
        DisplayName: DisplayMode
        Description: DisplayMode
        DataType: Text
        Default: =DisplayMode.Edit
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        DataType: Record
        Default: |-
          ={
              AllowScan: false
          }
      OnAction2SelectedBehaviour:
        PropertyKind: Event
        DisplayName: OnAction2SelectedBehaviour
        Description: OnAction2SelectedBehaviour
        ReturnType: Boolean
        Default: =true
      OnActionSelectedBehaviour:
        PropertyKind: Event
        DisplayName: OnActionSelectedBehaviour
        Description: OnActionSelectedBehaviour
        ReturnType: Boolean
        Default: =true
      OnEventBehaviour:
        PropertyKind: Event
        DisplayName: OnEventBehaviour
        Description: OnEventBehaviour
        ReturnType: Boolean
        Default: =true
        Parameters:
          - Event:
              Description: Event
              DataType: Text
              Default: ="Testo"
      SearchKeyword:
        PropertyKind: Output
        DisplayName: SearchKeyword
        Description: SearchKeyword
        DataType: Text
      SearchPlaceholderCaption:
        PropertyKind: Input
        DisplayName: SearchPlaceholderCaption
        Description: SearchPlaceholderCaption
        DataType: Text
        Default: ="Testo"
      SetFocusAction:
        PropertyKind: Action
        DisplayName: SetFocusAction
        Description: SetFocusAction
        ReturnType: Boolean
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```

## NotificationDialogComponent

<img width="640" height="40" alt="image" src="https://github.com/user-attachments/assets/7da7a859-5e94-4c07-9b22-795915e6c48c" />

```powerfx
ComponentDefinitions:
  NotificationDialogComponent:
    CustomProperties:
      Context:
        PropertyKind: Output
        DisplayName: Context
        Description: Context
        DataType: Text
      DisplayProperties:
        PropertyKind: Input
        DisplayName: DisplayProperties
        Description: DisplayProperties
        DataType: Record
        Default: |-
          ={
              Type: 0,
              Message: "NotificationText",
              Context: "NotificationContext",
              Dismissable: true,
              DismissIcon: Icon.Cancel
          }
      OnDismissEvent:
        PropertyKind: Event
        DisplayName: OnDismissEvent
        Description: OnDismissEvent
        ReturnType: Boolean
        Default: =true
      ThemeScheme:
        PropertyKind: Input
        DisplayName: ThemeScheme
        Description: ThemeScheme
        DataType: Record
        Default: |-
          ={
              PrimaryColor: ColorValue("#742774"),
              ForegroundColor: ColorValue("#FFFFFF"),
              ForegroundAltColor: ColorValue("#000000"),
              BackgroundColor: ColorValue("#202020"),
              DarkThemeScheme: true,
              WarningColor: ColorValue("#FFF000"),
              HighlightColor: ColorValue("#CACACA40"),
              SeparatorColor: ColorValue("#CACACA40"),
              HeadingColor: ColorValue("#303030"),
              HintTextSize: 10.00,
              DefaultTextSize: 13.00,
              Subtitle1TextSize: 20.00,
              Subtitle2TextSize: 18.00,
              TitleTextSize: 32.00
          }
```