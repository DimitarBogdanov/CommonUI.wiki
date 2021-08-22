This wiki page goes over multiple methods you might find useful in your projects. Pay attention if there's an `:` or `.`, as this is critical and might take hours to bug-fix if skipped over. I recommend you have a look at [Basic usage](https://github.com/DimitarBogdanov/CommonUI/wiki/Basic-usage) before jumping into this page.

You might be interested in [Static functions](https://github.com/DimitarBogdanov/CommonUI/wiki/Static-functions) as well.

## CommonUI:AddComponent(component)
This method adds a component table to the internal list of components, and returns an ID. In simpler terms, this allows the component to receive events, such as mouse clicks or key presses.

## CommonUI:DrawComponent(id)
This method calls component:Draw() on a component, which is found by its ID. See example for GetComponent() for usages.

## CommonUI:GetComponent(id)
This method returns a component table by its ID.

Getting the component by ID instead of storing the table yourself is recommended best practice, as it ensures that you don't keep references to components that might not exist anymore, therefore introducing bugs that don't get caught by errors.

```lua
-- Create a label component
local labelId = CommonUI:AddComponent(
    CommonUI.NewLabel(
        2, 2,
        "Hello, world!",
        colors.black, colors.white
    )
)

-- Get the component table at a later point
local component = CommonUI:GetComponent(labelId)

-- Do something with the component!
CommonUI:DrawComponent(labelId)
````

## CommonUI:AddAndDrawComponent(component)
This shortens the above example to just one function call - it adds, and then draws, the given component. This function also returns the ID of the new component. It is recommended to not store the ID of components you won't need, such as buttons - if you add them with AddAndDraw, having another line to draw them is redundant, and thus you don't need the ID.
```lua
CommonUI:AddAndDrawComponent(
    CommonUI.NewButton(
        "Hi!",
        2, 2,
        true,
        colors.white, colors.black,
        function()
            print("What's up?")
        end
    )
)
```

## CommonUI:ClearComponents()
This clears the internal list of components. This means that, for example, buttons you added previously will no longer get events - they don't exist to CommonUI anymore. This is usually followed by a CommonUI.ClearScreen()
```lua
local function ShowHomeScreen()
    CommonUI:ClearComponents()
    CommonUI.ClearScreen(colors.white)
    CommonUI.DrawHeader("Home", colors.green, colors.white, 1)
end

ShowHomeScreen()
```