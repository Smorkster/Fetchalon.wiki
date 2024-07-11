"Tool" is the name of scripts that can do a little bit more than the more simplified functions. These have their own GUI and will be loaded so that they can be reused, rather than run again.

The first decision to take, is if the GUI is to be placed inside the main GUI, or to have its own separate window. Depending on that decision, the scriptfile, and all of its assets, must be placed in the correct folder:

  * For tools with their own window, place the script in the "SeparateTools"-folder.
  * For tools that wants its GUI inside the main GUI.

# Separate tool

When creating a separate tool, all handling of any GUI will be up to the author.

# Paged tool

When creating a paged tool, there are some guidelines that must be followed:

  * All files must have the same base name
  * These files must be used:
      * Tool.psd1 - This contains all localized strings. Placed in the Localization folder, under the same culture specified for the main Fetchalon script
      * Tool.psm1 - The code for the tool. Placed in the Scripts\PagedTools folder.
      * Tool.xaml - The main GUI definition. Placed in the GUI folder.

## Tool.psd1

The localized hashtable will be available as part of the DataContext of the page (main window/page for the tool) and is accessible with the variablename MsgTable.

The hashtable will also be available in the synchronized hashtable that is sent as argument to the module.

### Formating / file content
The file must be formated as:

    ConvertFrom-StringData @'
    VarName = Some text
    ...
    '@

### Example usage

To use localization in the GUI-XAML code, create a binding to the DataContext of the top page:

`<TextBlock Text="{Binding ElementName=Window, Path=DataContext.MsgTable.ContentTblOutputTitle}" />`

To use localization in the code; here `$syncHash` is a variable that the main hashtable from arguments is saved to:

`$syncHash.Data.msgtable.StrTestString`

## Tool.psm1
This must be a PowerShell-module to enable easy switching of context when going between tool/functions/searching in the main window.

When the code is called, an synchronized hashtable will be available with useful collections and hashtables. This will be available in `$args[0]` for the script.

The hashtable contains these keys:

  * Bindings - An hashtable containing an ObservableCollection for each found control in the XAML. These collections will contain binding objects for when binding dependency properties.
  * Code - An hashtable that can be used to place scriptblocks or other kind of code
  * Controls - An synchronized hashtable that contains all named controls in the XAML-file. If a controls does not have attribute Name="SomeName", it will not be detected and can not be found in Controls
  * Data - An hashtable intended to hold various data the author wants to use in the module code
        Data will always have the variable "MainWindow" containing a reference the object for suite main window. This can be used to set as owner when calling Show-MessageBox from GUIOps
  * DC - An hashtable containing all binding-connections that was created at startup. This is very usefull when running code in a runspace, in that you do not have to call a GUI-dispatcher to invoke an action for every data update. Instead you call the binding by the name of the control and the index of the dependency property that was targeted for this binding.
    * To use a binding, reference the control by name inside DC, and then the index:
      * `$syncHash.DC.ProgressBar[0] = [double] 2` - here we update the value of a progressbar to '2'
  * Errors - An ArrayList intended for the author to store errors
  * EventSubscribers - A collection that can be used to save object event subscribers, any subscriber placed here, will be closed when the main window is closed
  * GenErrors - An ArrayList that is mainly used to store errors when creating the Page-object. Though this will be available to the module
  * Jobs - Hashtable intended to store PsCustomObjects for runspace and its await handle
  * Page - This is the GUI XAML-page object of the tool that will be loaded inside the main GUI
  * Root - The full path of the folder for the suite

### Binding control values

When binding controlproperties, this should be done as early as possible in the code.

To set up what is to be bound, first create an ArrayList, then collect the properties for each control. Each entry must be a hashtable, formated per control and then a collection of propertynames and values:

`@{ CName = <ControlName> ; Props = @( @{ PropName = <Property name> ; PropVal = <Intended property value> } ) }`

Where:

  * CName = The name of the control set in XAML
  * Props = An collection of <PropName,PropVal> hashtables
  * PropName - The name of the dependency property to have bound, this must be available and correctly spelled. The binding function will append "Property" when setting the binding. So when i.e. binding value to a progressbar, only "Value" is needed
  * PropVal - The intended start value. This value will be used from start. Any value set in XAML will be overwritten.

After the collection is created, make a call to BindControls with the main hashtable and the collection as arguments.

The full code for binding can thus look like this:

    $controls = [System.Collections.ArrayList]::new()
    [void]$controls.Add( @{ CName = "ProgressBar" ; Props = @( @{ PropName = "Value"; PropVal = [double] 0 } ; @{ PropName = "Maximum" ; PropVal = [double] 100 } ) } )
    BindControls $syncHash $controls

### GUI codebehind for running a tool
When an menuitem gets clicked in the main window, this is what will happen:

  * If the tool is not loaded, the GUI and a synchronized hashtable (in this document named hashtable) is created. The hashtable is then sent to the module to make the controls available.
    * A Page-object is created from the Xaml-file (see function CreatePage in the GUIOps-module)
    * The creation will return the hashtable
    * Any localized strings is imported and will be stored in $hashtable.Data.msgTable
      * To enable bindings for the strings in the Xaml-code, the localized strings will also be stored in an PsCustomObject in the DataContext of the Page-object
      * The Page is then added as a resource in the main GUI window. This enables using navigation to the tool GUI.
        * The hashtable will also be available in the mainwindows resources with the name "LoadedPage" to make all data available for debugging
      * If the tool is "Send-Feedback", a list of all functions and tools is created and set as a resource for the tool. This so function/tool can be selected for feedback
      * If SearchedItem has the same objectclass as specified in the ObjectOperations-parameter in the CodeInfo for the tool, SearchedItem will be stored as a resource for the tool, named SearchedItem. This way, the tool can start operating on the object when the tool is loaded
      * With all objects created, the main GUI uses navigation to display the tool GUI
 * If the tool has already been loaded, the main GUI will navigate to the tools GUI

## Tool.xaml

The Xaml-file must have the top (root) element as a Page-control for the loading to work. The GUI will by default look like the rest of the main window GUI, but any separate styling is available to the author.

Controls using text-fields can utilize bindings for the localized strings defined in the psd1-file by using a binding like this:

    {Binding ElementName=Window, Path=DataContext.MsgTable.StrCharLimits}

  * The elementname must be the name the top element is given, in this example the page is named Window
  * The variablename of the localized string is used in the hashtable MsgTable, in this example StrCharLimits