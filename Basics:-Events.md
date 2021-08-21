Components can support various events. This is done with an OnEvent function. Let's take a look at a simple one:

```lua
OnEvent = function(self, eventName, data)
    if eventName == "mouse_click" then
        local btn = data[1]
        
        if btn == 1 then
            -- onClick() is a function we have declared somewhere else
            onClick()
        end
    end
 end
```

Here's the gist of it: we define a function with 3 arguments: `self`, `eventName` and `data`. The `self` argument is needed, because the function is called in an OOP manner upon the component. There's a great [post on the ROBLOX Developer Forum](https://devforum.roblox.com/t/all-about-object-oriented-programming/8585) about how OOP works in Lua.

The second argument is the event name. You can expect keyboard and mouse events (you can find a list of all events at the bottom of the left bit of the [CC:T docs](https://tweaked.cc/)). Additionally, there are 2 other events - `gain_focus` and `lose_focus`, both without arguments. These are called when a component is clicked - and thus focused. This is useful for components such as text fields, which may want to flash the cursor when clicked, and then wait for a `mouse_click` event to move the cursor to the appropriate location. `gain_focus` is always fired before other events.

The third argument is the event parameters, which are put into a table. Keep in mind that this does **not** include the event name as the first argument! This should always be expected to be a non-nil table.