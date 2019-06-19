The Visual Studio Code user interface has a workbench with the following areas:
* Title bar
* Activity bar
  * The following items are built-in:
    * File explorer
    * Search
    * Source code control (Git integration)
    * Debugger
    * Extension management
  * We "contribute" a "view container" to the activity bar--the "sparkle" logo that selects our views
* Side bar
  * We "contribute" two "views":
    * a list of logins, and 
    * a list of sessions
  * Because a single login can create multiple sessions, we need both lists
* Editor group
  * This is where the text files are viewed and edited
  * While it is possible to create custom views, the recommended practice is to try to use the existing ones
  * Editing JSON is a decent substitute for traditional forms
* Panel
  * We can create an "output channel" (essentially a transcript)
* Status bar
  * We can create a status bar item, put information in it, and respond to clicks
