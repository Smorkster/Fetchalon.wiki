These modules are imported when the main GUI is loaded and will automaticaly be available for all functions and tools.

# ConsoleOps.psm1

A collection of functions for doing operations inside a PowerShell-console. Available functions:

  * AskDisplayOption - Ask the user how data in specified file should be displayed
  * GetConsolePasteInput - Reads input from the console. The data is pasted with Ctrl + V
  * GetUserChoice - Display a question and run loop until a correct ansver, number up to MaxNum, or Y/N, is entered
  * StartWait - Initiates sleep with a progressbar and the defined text in the console
  * TextToSpeech - Use speech synthesizer to play a message

# FileOps.psm1

Functions to operate on files. Available functions:

  * EndScript - Print a message to inform that the script have finished and can be exited
  * GetScriptInfo - Get code information for assigned code. See CodeInfo
  * GetUserInput - Creates a file for input from user, then returns its content
  * NewErrorLog - Create a new errorlog object
  * NewLog - Create a new log object
  * NewSurvey - Create a new survey object
  * WriteErrorlog - Write error to errorlogfile
  * WriteLog - Writes to log-file
  * WriteOutput - Writes output to a file in the Output-folder
  * WriteSurvey - Write survey to file

# GUIOps.psm1

Functions to create, or operate with, GUI objects. Available functions:

  * BindControls - Create bindings between controls and an associated collections of predefined values
  * CreatePage - Create a synchronized hashtable for an WPF-page
  * CreateWindow - Creates a WPF-window, based on XAML-file with same name as the calling script
  * CreateWindowExt - Creates a synchronized hashtable for the window and binds listed properties of their controls to datacontext
  * Show-MessageBox - Display a messagebox with given text
  * Show-Splash - Shows a small window at the center of the screen with given text. To control the splash screen, these functions are available:
    * Close-SplashScreen - Close the splash screen
    * Update-SplashProgress - Update the progressbar in the splashscreen
    * Update-SplashText - Update the text in the splashscreen

# RemoteOps.psm1

Functions to operating on remote computer. Available functions:

  * RunCycle - Create a job that will check for updates for distributed applications
  * SendToast - Send a toastmessage to designated computer

# SysManOps.psm1

Functions for operating against SysMan. Available functions:

  * ChangeInstallation - Changes installed version of a deployed application for given computer
  * GetSysManComputerId - Get the internal id in SysMan for a given computer
  * GetSysManUserId - Get the internal id in SysMan for given user
