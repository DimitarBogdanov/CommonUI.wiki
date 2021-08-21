CommonUI is based on an OOP principle. This enables software, such as operating systems, to create multiple windows with one requested module.

```lua
-- We can put the .new() directly after the require, to save on line count
-- Static methods also get returned, so it works in our case.
local CommonUI = require("commonui").new()

-- We use : for anything related to drawing and managing existing components
-- We use . for drawing static things (e.g. CommonUI.DrawHeader()) and creating components (e.g. CommonUI.NewLabel())
-- ClearScreen takes in a color argument for convinience - it clears the screen with that color set as background
CommonUI.ClearScreen(colors.white)

-- Create a new button component, add it to the component list, and draw it
CommonUI:AddAndDrawComponent(
    CommonUI.NewButton(
        "Click me!",  -- Button text
        2, 2,         -- x and y position
        true,         -- is the button a big or a small one?
        colors.black, -- background color
        colors.white, -- foreground (text) color
        function()    -- gets called when the button is clicked
            term.setCursorPos(2, 10)
            print("Hi!")
        end
    )
)

-- This is really important! Without this line, the program won't start
-- listening for button clicks, text field input, etc.
CommonUI:BeginEventLoop()
```