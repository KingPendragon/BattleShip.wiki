**The document below is a list of comments found in the VB code base and brief description about what need to be done:**

## DeploymentController.vb 
### ## There are additional buttons that are missing that need to be added to the source code.

FIXME: Under the comment of 'Calculate the row/col clicked
Documentation provided to fix:
'Draw the Left/Right and Up/Down buttons
'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)
'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)
'SwinGame.DrawText("U/D", Color.White, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)
'SwinGame.DrawText("L/R", Color.Gray, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)

### ### Add the text for the screen showing the player's fleet of ships

FIXME: Under the comment of 'DrawShips
'SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
'Else
'SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)

'SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
'SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT)

### ##Modifying the play button

FIXME: 'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)
            'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)

## MenuController.vb

### ##Create the DrawMainMenu to the screen when paused

TODO: Under the comment of ''' Draws the main menu to the screen.
'Clears the Screen to Black
'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)
TODO:'Clears the Screen to Black
'SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)

FIXME: Under the comment of''' The menu text comes from the _menuStructure field. The level indicates the height
    ''' of the menu, to enable sub menus. The xOffset repositions the menu horizontally
    ''' to allow the submenus to be positioned correctly.
'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)

## UtilityFunctions.vb

FIXME: Under the comment of '' Draws the player's grid and ships.
'SwinGame.FillRectangle(Color.Blue, left, top, width, height)

FIXME Under the comment of 'Draw the grid
'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP