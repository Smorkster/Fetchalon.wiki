CodeInfo is a section of parameters to describe the function or tool. It is formated like PowerShell's Comment Based Help. Most parameters are optional, but will make the function/tool easier to locate or will be more manageable.

# Mandatory parameters
The "**State**" parameter must be listed in the section, otherwise no menuitem will be created, and the function or tool can not be launched.

For functions, the CodeInfo _**must**_ be inside the '{}' brackets and before any code.

For tools the CodeInfo _**must**_ be at the start of the file.

# Reserved parameters

### Parameters that can not be set in CodeInfo text
These parameters will be taken from functionname, filename
  * **Name** - Name of the function/tool. This will be the name of functions, or the basename of the file/-s for the tool

#### Reserved for internal use
These are used by the main script for tools
  * **BaseDir** - Basedirectory of script file
  * **Localization** - File for localization for script
  * **PageObject** - Object for tool script to access controls and some default created lists
  * **Process** - Object for script process
  * **PS** - Full path of psm1 file for tools
  * **Xaml** - Full path for Xaml-file for tools
  * **Separate** - Indicate if the tool is loaded in separate window, or loaded with an Xaml-page in the main GUI. This will be set depending on if the tools files are located in the "SeparateTools" or "PagedTools" folder.

# Parameters available for both functions and tools
  * **AllowedUsers** - `[String[]]` List of user id's for people that are allowed to use funection/tool. This superseeds RequiredAdGroups
  * **Author** - `[String]` AD-name of author of tool/function
  * **Depends** - [Reserved for future use]
  * **Description** - `[String]` Description of function/tool. This is used for the tooltip of the menuitem
  * **InvalidateDateTime** - `[DateTime String]` A datetime string, defining when the tool/function ends being valid. Before this date and time, there will be no menuitem to run it. If the string can not be parsed, this parameter will be ignored.
  * **MenuItem** - `[String]` A short string that is used as the text for the menuitem to describe the function/tool.
    * If this is not set, the text in Synopsis will be used.
    * If Synopsis is not set, the name of the function/tool will be used.
  * **RequiredAdGroups** - `[String[]]` A list of AD-groupnames the user must be a member of to be able to use. If the user is not a member, the function/tool will not be visible
  * **State** - `[String]` Production state of the function/tool.
    * Available values:
      * Test
      * Dev
      * Prod
  * **SubMenu** `[String]` Name of the designated submenu the menuitem for functions/tools to be placed
  * **Synopsis** - `[String]` A short description of the function. This is displayed in the Output-view for functions, as tooltip for the textblock for functionname.
  * **ValidStartDateTime** - `[DateTime String]` A datetime string, defining when the tool/function starts being valid. Before this date and time, there will be no menuitem to run it. If the string can not be parsed, this parameter will be ignored.

# Parameters available for functions only
  * **InputData** - An input variable that is to be used in the function. The input will be available as a textbox when starting the function
    * To specify input, use this format `.InputData VariableName, True, Variable description`, where:
      * VariableName - Name of the input.
      * True - Specifies that the input is mandatory, any other value makes the input optional.
      * Variable description - A description for the purpose of the input, this will also be displayed when starting the function.
  * **InputDataList** - A list of available options as input. The list will be displayed in a combobox when starting the function.
    * To specify an optionlist, use this format `.InputDataList VariableName | True | Variable desciption | DefaultValue | Optionslist` where:
      * VariableName - Name of the input.
      * True - Specifies that the input is mandatory, any other value makes the input optional.
      * Variable description - A description for the purpose of the input, this will also be displayed when starting the function.
      * DefaultValue - If a default value is to be used. For this to work, the value must be present in the optionslist and spelled correctly
      * Optionslist - A list of options to be used. All values will be treated as strings, and the entered value will be sent as a string to the function.
  * **InputDataBool** - Input specified as a boolean. The input will be available as a checkbox when starting the function.
    * To specify an bool variable, use this format `.InputDataBool VariableName, Variable desciption` where:
      * VariableName - Name of the input.
      * True - Specifies that the input is mandatory, any other value makes the input optional.
      * Variable description - A description for the purpose of the input, this will also be displayed when starting the function.
  * **NoRunspace** - `[None]` Used to signal that the function should not be run in a separate runspace. Can be useful if data is not properly sent to runspaces.
  * **Note** - `[String]` Used to place temporary information about running the function. The note can be used for information and warning. If it is a warning, the message must be acknowledged before input can be entered and/or the function can be run.
    * To specify a Note, use this format: `.Note <Info|Warning> | Note text`
  * **OutputType** - `[String]` How is the outputdata formated. If none or other than available is set, `[String]` will be used as default,
	  * If OutputType is set as List, the list can contain PsCustomObjects like belove and a list of hyperlinks will be created: `[pscustomobject]@{ Address = $UrlToNavigateTo; Text = $TextToDisplayForTheLink ; Type = "Hyperlink" }`
	  * Available types:
		  * String - This will be displayed in a simple textblock
		  * ObjectList - The data is displayed in a datagrid with a row for each pscustomobject and columns for each of the parameters
		  * List - The data is displayed in a listbox, mainly intended for a list of strings
		  * None - If no data is returned from the function. If this is used no outputhistory is put in the outputhistory-menu
		  * $null - This will be the value if OutputType-parameter is not set in function-info. Output will then default as String.
  * **SearchedItemRequest** - `[String]` Indicate if SearchedItem from the main GUI is to be copied to the function, and also if the function is dependet of it.
	  * If Required is set, the menuitem will not be visible if no AD-object is loaded from search or an AD-object of other objectclass was searched for.
	  * Available values:
		  * Allowed - Meaning that if no SearchedItem is loaded, the function can be used, is SearchedItem is loaded it will be sent to the function
		  * None - SearchedItem is ignored and the function will always be visible
		  * Required - SearchedItem is required for the function, if no AD-object is loaded, or object is of other objectclass, the menuitem is not visible

# Parameters available for tools only
  * **ObjectOperations** - `[String]` What type of objectclass is the function/tool targeting.
    * If this is used, the menuitem for the tool will be inserted in the corresponding functions-menu. If SearchedItem is loaded, and it has the same objectclass as specified in ObjectOperations, it will be copied to the `DataContext` of the tools main Page object when the tool is opened, or when made visible.
    * If this is not set, the menuitem for the tool will be placed in the general "Tools"-menu.
