# Localization
Most things for Fetchalon can be localized to both make it easier handling all the text strings, and also to make it easier translate it to other languages.

To use the localization functionality of the Fetchalon suite, all localization-files must be located in the Localization-folder, under a subfolder named for the same culture name that is used for Fetchalon. The culture name uses the cultures IetfLanguageTag.

When localization is imported, Import-LocalizedData is used. Thus check its [documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/import-localizeddata) for how to specify culture and to name the subfolder.

To specify localization, the functionality of culture in .Net is used and to use the same culture globaly in Fetchalon, the variable `$culture` is used at the start of the main script file.

There are two ways to use another culture than the default swedish:
 * Change the value of the variable. The file is `Fetchalon.ps1`, located in the `Scripts` folder.
 * Specify another culture name as the first argument when running the main file:
   * I.e. .\Script\Fetchalon.ps1 en-GB


## Localization for functions
Functions use a file for each respective objecttype, i.e. functions for computer objects, use the file `ComputerFunctions.psd1`.

Variables should use a preset format, to avoid collitions inside the localization data, and be easier to locate. The format uses the functionname as prefix, followed by a specific variblename:

For function `Get-LastBootUpTime` there is variable `GetLastBootUpTimeNoData`.

## Localization for tools
For tools that use the page-format, i.e. uses XAML and will be presented in the main window, use their own localization-files and must have the same name as the module-file, with `psd1` as fileextension.

## PropHandler localization
Like localization for functions, PropHandlers have their localization data in a specified file for their respective objecttype. The file name is formated like this:

```
<ObjectType name>PropHandlers.psd1
```

I.e.

```
ComputerProphandlers.psd1
```

### Description and title
For a PropHandler, its description and title (the text displayed on the PropHandler-button) use specific variablename formats:
 * Description - HDesc\<ObjectType>\<Source>\<Propertyname>
   * I.e. HDescComputerAdMemberOf
 * Title - HT\<ObjectType>\<Source>\<Propertyname>
   * I.e. HTComputerAdMemberOf

### Localized text
To specify a localization variable to be used inside a PropHandler the variable name must use the following format:

```
PL\<ObjectType>\<Source>\<Propertyname><Variablename>
```

To use a localization variable, use the runspace available hashtable `$PropLocalization`:

```
$PropLocalization.PLComputerOtherIsOnlineStrOnline
```

## Property name localization

The name of a property of SearchedItem can be localized in the display. This can make displaying some properties easier to understand.

To localize a property name, place a variable in the localization-file for the PropHandler of the same objectclass as the SearchedItem. Just like for the PropHandler.

The name format is like for PropHandler, but prefixed with "PNL":

```
PNL<ObjectType><DataSource><PropertyName>
```

I.e.

```
PNLComputerOtherSharedAccount
```

If a propertyname is localized, the actual name will be displayed in the tooltip for the infoicon next to the property

## Property description

For properties that needs an explanation about what they are, what they are used for or maybe its content, a description can be used in the localization file for the corresponding objectclass prophandler localization file.

Say that the AD-property ``MemberOf`` for a user needs an explanation, a localization variable is placed inside the ``UserPropHandlers.psd1`` file.

The variable naming is similar to name localization, but with ``PD`` as prefix:

```
PD<ObjectType><DataSource><PropertyName>
```

I.e.

```
PDUserADMemberOf
```
