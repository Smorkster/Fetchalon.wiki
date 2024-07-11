
Functions are located in separate PSModule-files, one for each type of designated AD-objectclass, in the folder **Modules**. The files are:
  * **ComputerFunctions.psm1** - For AD-objects with objectclass _computer_
  * **DirectoryInfoFunctions.psm1** - For folder-objects, these will get objectclass set to _DirectoryInfo_ in the mainscript
  * **FileInfoFunctions.psm1** - For file-objects, these will get objectclass set to _FileInfo_ in the mainscript
  * **GroupFunctions.psm1** - For AD-objects with objectclass _group_
  * **PrintQueueFunctions.psm1** - For AD-objects with objectclass _printQueue_
  * **UserFunctions.psm1** - For AD-objects with objectclass _user_
  * **OtherFunctions.psm1** - This contains functions that does not depend on objectclass or AD-objects
  * **O365DistributionlistFunctions.psm1** - For Distributionlists in M365
  * **O365ResourceFunctions.psm1** - For Resource-objects in M365
  * **O365RoomFunctions.psm1** - For Room-objects in M365
  * **O365SharedMailboxFunctions.psm1** - For SharedMailbox-objects in M365
  * **O365UserFunctions.psm1** - For User-objects in M365
  * **SeparateToolsFunctions.psm1** - Used to start other tools and applications


When writing a function, the name must be unique. Good practice is to use approved verbs, and a descriptive wordcombination.

At the beginning, before any code, there must be CodeInfo to describe the function. Without this, the function will not be loaded into the GUI. For more detailed information about CodeInfo, see below.

After the CodeInfo, you can have the `param ( $InputData )` statement, and then continue with the code.

When the function is finished, return the data using normal `return`. See OutputType below for how the data is to be formated.

If an error has occurred, you can use the `throw` keyword inside the function to end operations with a message. This will be displayed as an error in the Output-view.

If you want to use language localization for strings, the variable will be available through the `IntMsgTable` hashtable that is imported when the module is loaded.

A function can have input in four different variations:
  * _None_
  * _SearchedItem_
  * _InputData_
  * _SearchedItem_ and _InputData_
    * When both are sent to the function, SearchedItem will always be the first parameter, and InputData the second.

### SearchedItem
If the function is to operating on the object that was searched for in the main GUI, as PsCustomObject with all available properties of the AD-object will be sent as a whole.

### InputData
When inputdata from the user is wanted, the data will be sent to the function as a hashtable as Name > String pairs. The entered inputdata will be available with the word that is set as the variable name in CodeInfo. The data will be sent formated as string, so any tokenization is up the author of the function.