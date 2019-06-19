The VSCode concept of a workspace is a [bit](https://stackoverflow.com/questions/44629890/what-is-a-workspace-in-vs-code) [confusing](https://www.reddit.com/r/vscode/comments/9z1b34/totally_confused_by_workspaces_and_folders_in/). 

### File
When you open one or more files, VSCode is basically a sophisticated text editor. While most VSCode features are available in this mode, it does not save settings or reapply them when the files are reopened.

### Folder
In addition to opening files, VSCode can open a *folder* and allows the user to perform various file management operations (add, delete, move, copy, rename, etc.). VSCode provides a tree view that can be used to navigate the file hierarchy. 

A folder is an *implicit* **workspace** (see below) and you can configure the IDE with local settings. These settings are saved in `./.vscode/settings.json and when the folder is reopened, the settings will be reapplied. 

### Workspace

When dealing with a *single folder* (see above), VSCode saves settings in a hidden folder in the root folder. VSCode also has the concept of a **workspace** that can define an ordered collection of folders and local settings. The workspace definition and configuration is saved as a `<name>.code-workspace` file (this file doesn't need to be in the folder, but could be). A workspace can contain zero or more folders. 

##### No Folders
If there are no folders in a workspace, then the definition simply contains local configuration settings. This might be useful if you want to use the IDE to work with various individual files and use custom configuration settings across the various files.

##### One Folder
If there is exactly one folder in a workspace, then it is similar to the Folder mode (see above), but instead of a hard-coded file in a hidden folder in the root folder, the settings can be saved outside the folder and opened directly from the operating system file explorer.

##### Multiple Folders
VSCode calls a workspace with two or more folders a [Multi-root Workspaces](https://code.visualstudio.com/docs/editor/multi-root-workspaces). The typical use case is when you are working with multiple folders in unrelated places (e.g., *code* in /opt and *settings* in /etc). 

A significant characteristic of a multi-root workspace is that the first folder carries special significance (presumably a carry-over from the one-folder implicit workspace model). In order to maintain the proper value of `rootpath`, a deprecated read-only internal variable, a change in the first folder causes the window to be [reset](https://code.visualstudio.com/api/references/vscode-api): 

> If the first workspace folder is added, removed or changed, the currently executing extensions (including the one that called this method) will be terminated and restarted so that the (deprecated) rootPath property is updated to point to the first workspace folder. 
