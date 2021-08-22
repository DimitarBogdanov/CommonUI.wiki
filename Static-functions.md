### Please note: functions that create components (e.g. CommonUI.NewButton) are NOT included in this page - refer to their respective component page!

All functions in this page should be called with a dot (`.`) instead of a colon (`:`).

## CommonUI.new()
Creates a new instance of CommonUI. This enables you to use methods such as [CommonUI:AddComponent()](https://github.com/DimitarBogdanov/CommonUI/wiki/Advanced-usage#commonuiaddcomponentcomponent).

## CommonUI.DrawBox(x, y, width, height, color)
This function draws a box of the specified color.
```lua
CommonUI.DrawBox(2, 5, 10, 8, colors.green)
```

## CommonUI.DrawHeader(text, bgColor, fgColor, yPos)
This function draws a 3-line full-width box at the given y position. It's meant to be used as a header, e.g. something that says which page you're on.
```lua
CommonUI.DrawHeader("Homepage", colors.blue, colors.white, 1)
```

## CommonUI.DrawFooter(text)
Adds an one-line, full-width footer at the very bottom of the screen with the specified text.
```lua
CommonUI.DrawFooter("Copyright 2021")
```

## CommonUI.ClearScreen(color)
Sets the given color as the background color, and then clears the screen. It also positions the cursor at 1;1.

## CommonUI.SetColors(bgColor, fgColor)
Shorthand for calling term.setBackgroundColor() and term.setTextColor().