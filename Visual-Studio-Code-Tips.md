# Visual Studio Code Tips

## Keyboard Short Cut (Windows)
Short cut| Function
---------|---------
 Ctrl+N  | (New File)
 Ctrl+F  | (Find)
 Ctrl+`  | (Terminal)
 Ctrl+W  | (Close current tab)
 Ctrl+P  | (Go to file)
 '...'   |go to file
 '>'     |show run command
 Ctrl+T | (Go to symbol in the workspace)
 Ctrl+F2 or Ctrl+Shift+L | (Change all occurences)
 Ctrl+/ | (comment)
 Ctrl+Space | (Invoke IntelliSense)
 Ctrl+click | (Go to the definition)
 Ctrl+Shift+G | (Open version control)
 Ctrl+Shift+P or F1|  (Command Palette...)
 Ctrl+Shift+[|  (Fold the code)
 Ctrl+Shift+] | (Unfold the code)
 Ctrl+Shift+K | (Delete line)
 Ctrl+K Ctrl+0|  (Fold all sections)
 Ctrl+K Ctrl+J | (Unfold all sections)
 Ctrl+K Z | (Toggle Zen Mode)
 Alt+Z |(Word Wrap)
 Alt+number| (Switch to tab n)
 Alt+Arrow up|(Switch the line to up)
 Alt+click |(Add cursor)
 Shift+Alt+F| (Format)
 Shift+Alt+arrow down| (copy the line to below))
Ctrl+Shift+Alt+DownArrow or Alt+Shift+click| (Box selection)

## Edit Key bindings

You can also customize the short cut buy editing 'File/Preference/Keyboard Shortcuts', more convenient, you can edit 'Keybindings.json'.

`
    [
        {"key":"ctrl+1", "command": "workbench.action.openEditorAtIndex1"}
        {"key":"ctrl+2", "command": "workbench.action.openEditorAtIndex2"}
        {"key":"ctrl+3", "command": "workbench.action.openEditorAtIndex3"}
        {"key":"ctrl+4", "command": "workbench.action.openEditorAtIndex4"}
        {"key":"ctrl+5", "command": "workbench.action.openEditorAtIndex5"}
        {"key":"ctrl+6", "command": "workbench.action.openEditorAtIndex6"}
    ]
`

## Extentions
* sort:installs - sort by installs
* gitlens
* react native
* ESLint (npm install eslint/eslint --init, choose airbnb)
    
    open file/preference/settings

    `// Turns auto fix on save on or off.d
    "eslint.autoFixOnSave": false,`
* vscode-icons
* Debugger for Chrome

* Themeing
    * One Dark Pro
    * Hopscotch (Official)
    * Material Theme

## User snippets

Open 'File/Preference/User snippets', select a language you want to define
E.g: javascript.json

`
    "Print to console": {
        "prefix": "log",
        "body": [
            "console.log('$1');",
            "$2"
        ],
        "description": "Log output to console"
    }
`

You can also find predefined snippets from [vscode snippets](https://marketplace.visualstudio.com/search?target=vscode&category=Snippets&sortBy=Downloads):
* [JavaScript (E6) code snippets](https://marketplace.visualstudio.com/items?itemName=xabikos.JavaScriptSnippets)
* [Reactjs code snippets](https://marketplace.visualstudio.com/items?itemName=xabikos.ReactSnippets)
* [Serverless code snippets](https://marketplace.visualstudio.com/items?itemName=rafwilinski.serverless-vscode-snippets)

## Refactory
* Rename
    1. Select the definition
    1. Press 'F2'
    1. Input the new name
* Extraction
    1. Select the lines you want to factor out.
    1. Press 'Ctrl+.'
    1. Choose one of the respective 'Extract to...'

## Debug
One useful debug way is to 'Attach' the current running process
1. Open launch.json
2. Add the following config:
    `{
        "type": "node",
        "request": "attach",
        "name": "Attach to Process",
        "processId": "${command:PickProcess}",
        "port": 5858
      }`

## Tricks
1. Get started with the Welcome page.
1. 'Interactive Playground' to practise the features
1. Learn Keybindings from Command Palatte.
1. 