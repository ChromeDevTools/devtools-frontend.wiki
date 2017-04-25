# Module.json
module.json files define a module, with the following properties

### scripts
An array of javascript file included in this module. Path names here are relative to the module.json location
### skip_compilation
Like scripts, but no type checking is done on these files by Closure Compiler
### resources
An array of non-javascript files used by this module
### dependencies
An array of other modules used by this module
### extensions
An array of objects with a type property. Extensions can be queried through the runtime system, and accessed by code in any module.  Examples of type include "setting", "view", "context-menu-item".  Settings that appear in the settings screen (DevTools > F2 or via the menu) can be registered like so:

```
{
    "extensions": [
        {
            type: "setting",
            settingName: "interdimensionalWarpEnabled",
            settingType: "boolean"
            defaultValue: false,
            storageType: "session"
            title: "Show web pages from other dimensions"
        },
        ...
    ]
}
```

Settings can be stored in a global preferences store (default), localStorage, or a temporary session store.