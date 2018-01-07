Requests are events sent to the application to perform a key action, like adding a new unit to the map, or requesting user input. You will use requests in your extension to modify the project. Below is a list of requests (by category) and detailed information.

**Category**  
[Project](#project) ▪ [Object Editor](#object-editor) ▪ [Triggers](#triggers) ▪ [Windows](#windows) ▪ [Imports](#imports) ▪ [Misc](#misc)

### Project
 * createNewProject
 * requestOpenProject
 * requestSaveProject
 * requestCompileProject
 * requestOpenProjectMap
 * loadProject
 * requestProject
 * requestIdCounter
 * updateMapInfo

### Object Editor
 * newCustomObject
 * patchProjectObject

### Triggers
 * requestTriggers
 * updateTrigger
 * newTrigger
 * requestScriptingLanguages

### Windows
 * registerWindow
 * requestOpenWindow

### Imports
 * requestImportList
 * importFile
 * updateImport

### Misc
 * requestUserInput
 * responseUserInput
 * setGlobalSetting
 * setLocalSetting