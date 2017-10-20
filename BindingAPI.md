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
Callback that takes any number of API names as parameters. Called once, after all API names listed are published. Note that this cannot be used to run when BindingAPI initializes.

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

### playOverlay
###### `Sprite AlphaAPI.playOverlay(`[`AlphaAPI.OverlayType`](#overlaytype)`, string pngFilename, bool queue=nil)`
Will render the overlay sprites in the order they were called.  
`overlaytype`: the type of the overlay.  
`queue`: if specified, will put the overlay in a queue, where it is only played once all the previous queued animations are finished.  
`pngFilename`: the path to an image that should be played along with the overlay.
For the `pngFilename`, you can look at a template  
for each OverlayType in [overlays/resources/gfx/ui](https://github.com/FacemanFoothand/alphaapi/tree/master/examples/overlays/resources/gfx/ui)  
If `queue` is `true`, it will wait for potential other 
overlays (called with this function) to stop playing

### getScreenCenterPosition
###### `Vector AlphaAPI.getScreenCenterPosition()`
Returns the center of the screen (render position, not room position)  
Takes into account room size and scroll

### tableContains
###### `boolean AlphaAPI.tableContains(table, value)`
Returns true if the table contains the value

### tableIntersection
###### `table AlphaAPI.tableIntersection(tableA, tableB)`
Returns a new table that contains all values contained in both tables

### findFarthestChild
###### `Entity AlphaAPI.findFarthestChild(Entity)`

### findAllRelatives
###### `Entity AlphaAPI.findAllRelatives(Entity)`

### animateFamiliarCardinals
###### `AlphaAPI.animateFamiliarCardinals(familiar, up, down, right, left, idle, forceanim)`


### getChargeFireDelay
###### `number AlphaAPI.getChargeFireDelay()`
Returns the unmodified fire delay (for charge items)

### callDelayed
###### `AlphaAPI.callDelayed(fn, delay, sixtyFPS, ...)`
Calls a function `fn` in `delay` frames. sixtyFPS will, if true, run it in POST_RENDER.

### matchConfig
###### `boolean AlphaAPI.matchConfig(entity, `[`EntityConfig`](EntityConfig)` )`

### getEntityFromRef
###### `Entity AlphaAPI.getEntityFromRef(EntityRef)`
Useful because EntityRef.Entity is read-only.

### findNearestEntity
###### `Entity AlphaAPI.findNearestEntity(entity, entity_table, type, variant, subtype, max_distance, position)`
All except entity are optional. If position is provided it will search from there rather than entity.Position.

### compareEntities
###### `boolean AlphaAPI.compareEntities(entity1, entity2)`

### getLuckRNG
###### `boolean AlphaAPI.getLuckRNG(chance, luckFactor)`
Chance is `N + (player.Luck * luckFactor) in 100`

### getWeightedRNG
###### `string AlphaAPI.getWeightedRNG(weight_table)`
weight_table must be arranged 
``
{
    {
        name = "Option2",
        weight = 3
    },
    {
        name = "Option1",
        weight = 2
    }
}``


### hasTransformation
###### `boolean AlphaAPI.hasTransformation(transformationID)`

### createFlag
###### `flagID AlphaAPI.createFlag([name])`
If name is entered, it is added to AlphaAPI.CustomFlags.NAME.

Flags are assigned dynamically and as such work as a replacement for EntityFlags

### addFlag
###### `AlphaAPI.addFlag(entity, flagID)`

### clearFlag
###### `AlphaAPI.clearFlag(entity, flagID)`

### hasFlag
###### `boolean AlphaAPI.hasFlag(entity, flagID)`

### createStat
###### [`StatObject`](StatObject) `AlphaAPI.createStat(flag, value, modifier, respect_limit, limit)`
`Modifier` can be `*`, `+`, `-`, `/`, or `=`

### addStats
###### `AlphaAPI.addStats(StatObject, permanent)`
Adds a temporary or permanent stat.

## getHeightData
###### `HeightData AlphaAPI.getHeightData(entity)`
`HeightData` is a table containing:

    {
        FallingSpeed,
        Height,
        FallingAcceleration,
        InAir
    }

You may modify this table to control the height of any entity similar to tears.
InAir is for reading purposes only. 

## resetSpriteScale
###### `AlphaAPI.resetSpriteScale(tear, animPrefix="RegularTear")
Plays animation `animPrefix..N` where N is a number derived from the tear's scale. Good for tears with custom anm2 files!

## getLastBaseItem
###### `number AlphaAPI.getLastBaseItem()`
Returns the highest item ID from the base game. This has to be updated manually when a booster pack comes out.
