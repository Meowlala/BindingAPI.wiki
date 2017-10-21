# BindingAPI
This is the global variable that allows you to use the library

## Init Blob

Include the following blob at the end of your main.lua file, adjusting the `local START_FUNC = ` line to match your start function name.

This will be called after BindingAPI loads and render a warning if it does not load.

    local START_FUNC = start
    if BindingAPI then START_FUNC(BindingAPI)
    else if not __bindingAPIInit then
    __bindingAPIInit={Mod = RegisterMod("BindingAPIRenderWarning", 1.0)}
    __bindingAPIInit.Mod:AddCallback(ModCallbacks.MC_POST_RENDER, function()
    	if not BindingAPI then
    		Isaac.RenderText("A mod requires Binding API to run, go get it on the workshop!", 100, 40, 255, 255, 255, 1)
    	end
    end) end
    __bindingAPIInit[#__bindingAPIInit+1]=START_FUNC end

***

## Callbacks

### API_INIT
###### `BindingAPI.AddCallback("API_INIT", func, ApiId, ApiId, ApiId, ...)`
Callback that takes any number of API names as parameters. Called once, after all API names listed are published. Note that this cannot be used to run when BindingAPI initializes. It is recommended that you both add the vanilla callbacks and the mod callbacks in the function calleb by API_INIT, just so you can be sure that your mod doesn't do anything without the required APIs active. You probably want to work it like this, since it could otherwise lead to unwanted behaviour.

## Functions

### AddCallback
###### `BindingAPI.AddCallback(CallbackId, func, ...)`
Calls a function registered to the CallbackId via `BindingAPI.RegisterCallback` if applicable, else calls AppendCallback. In both cases passes in all parameters.

### RegisterCallback
###### `BindingAPI.RegisterCallback(CallbackId, func)`
Registers a CallbackId with this function. When AddCallback is called, this function will be called instead of AppendCallback.

### AppendCallback
###### `BindingAPI.AppendCallback(CallbackId, func, ...)`
Adds an object structured like so to an internal callback store:

    {
        Function = func,
        Parameters = {...}
    }

### GetCallbacks
###### `BindingAPI.GetCallbacks(CallbackId)`
Returns the list of callback objects as created by AppendCallback from the internal callback store.

### PublishAPI
###### `BindingAPI.PublishAPI(ApiId, apiVar)`
Stores an API Variable internally with ApiId to be used for looking it up. Calls API_INIT.

### GetAPI
###### `apiVar BindingAPI.GetAPI(ApiId)`
Gets an apiVar by its ApiId, as determined by PublishAPI.

### SetDependency
###### `BindingAPI.SetDependency(ModId, ApiId, ApiId, ...)`
Renders a text warning if any APIs are not loaded with the passed in ApiIds

### CallIfAPI
###### `BindingAPI.CallIfAPI(ApiId, FunctionName, ...)`
Calls `BindingAPI.GetAPI(ApiId).FunctionName(...)` if API is loaded.

### GetIfAPI
###### `BindingAPI.GetIfAPI(ApiId, VariableName)`
Returns `BindingAPI.GetAPI(ApiId).VariableName` if API is loaded.

### SetIfAPI
###### `BindingAPI.SetIfAPI(ApiId, VariableName, setTo)`
Sets `BindingAPI.GetAPI(ApiId).VariableName` to setTo if API is loaded.