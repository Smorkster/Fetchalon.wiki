A PropHandler is an object, containing code that can be run for a property value of an SearchedItem-object.

    There can be only one PropHandler per property.

## Mandatory formating

### Placement
Each object must be placed in the modulefile with the same name as the object type the PropHandler is targeting.

### Naming
Each PropHandler will be exported from the module as a variable, therefore the naming is important for the PropHandler to be accessible.

The name must follow this format: `PH<ObjectType><DataSource><PropertyName>`

Namingparts:
  * PH - This prefix must always be present
  * ObjectType - The objectclass of the SearchedItem. Available values are:
    * Computer
    * DirectoryInfo
    * FileInfo
    * Group
    * O365Distributionlist
    * O365Resource
    * O365Room
    * O365SharedMailbox
    * O365User
    * PrintQueue
    * User
  * DataSource - Where in the object is the property located. Availabled values are:
    * AD
    * Other
    * Exchange - This datasource is only added after an object was update or retrieved from MS Exchange
  * PropertyName - The name of the property

A possible name can be `PHComputerOtherSharedAccount`

The name of the PropHandler must be listed at the end of the file as an exported member.

### Object creation

The object must be a PsCustomObject and contain these properties:
  * Code - The code to be run for the property.
	* Title - A title for the PropHandler, this will also be used as text for the button that runs the code
	* Description - A short description about the PropHandler, this will be used as tooltip for the button that runs the code
	* MandatorySource - The datasource that identifies where the property is located in the object

### Coding the PropHandler

The code must be inside a string created with single quotations. When that PropHandler-code is to be run, it is started by 'dot sourcing' the code-string.

To access the value of the designated property, use `$SenderObject.DataContext.Value`. This will access the datacontext of the grid representing the property in the Output-view.

To update the value in the view, save the data to `$NewPropValue`. Note that this will not update anything on the actual object on server, only in the view of the main window.

The code will be run in a reparate runspace, to avoid freezing the main window. When started, the PropHandler-code will be appended with:

    param ( $syncHash, $SenderObject, $Modules )
    Import-Module $Modules
    $NewPropValue = $null

If the code contains ´$NewPropValue´, the code will also be appended with

		$syncHash.Window.Dispatcher.Invoke( [action] {
			$SenderObject.Parent.Children[5].Visibility = [System.Windows.Visibility]::Hidden
			$syncHash.Window.Resources[''CvsPropsList''].Source.Where( { $_.Name -eq $SenderObject.DataContext.Name } )[0].Value = $NewPropValue
			$syncHash.Window.Resources[''CvsPropsList''].View.Refresh()
		} )'

This is done so that the code should always include the variables `syncHash`, `SenderObject` and `Modules`, and that the value in view should be updated correctly.

### Availabled suite-variables
For PropHandlers there are variables that will be loaded into the runspace. These will ease the availability for some internal functionality and to make the PropHandler-code more readable.

#### PropLocalization
This is a hashtable of the localized variables created for the PropHandler.

To use the localization:

``` PowerShell
$PropLocalization.PLComputerOtherIsOnlineStrOnline
```

#### SearchedItem
This is a copy of the SearchedItem.

#### SenderObject
This is a copy of the Grid-control displaying the property in the property list.

To reach the name and value of the property use these, respectively:
 * $SenderObject.DataContext.Name
 * $SenderObject.DataContext.Value