# Title Screen Update

## What we have.

Currently we have a title screen that has a working play and quit option that work correctly, but there are a few changes we need to make. Some changes range from cosmetic while others are critical to the project.

## Quit button

One of the smaller changes we want to make is to the "Quit" button. Currently we have a banner pop up to double check with the player whether they want to quit or not. It says "are you sure?" with a yes and no option. 

The change we would like to make is that instead of having a pop up show with the yes / no option, we'll have the actual text of the title screen change to the "are you sure?" option. You will then click on the option a second time to actually quit the game. This way we avoid a clunky pop up in the game.

## Settings Page.

This is where serious changes will be made to the Title screen section. We want to add a settings page. Here are the following settings we're looking to implement:

 - Hue / Saturation value shift
 - Screen mode
 - Highlighted mode

### Hue / Saturation Value shift

This setting will allow the user to change a setting tied to their playable character sprite. Right now the sprite is white with blue and red accents. This setting should allow the user to change both the hue and saturation to this ship, resulting in a customizable ship color. With this setting it's important to display a small version of the ship in real time so the user can see the ship changing hue and saturation.

### Screen Mode
We want to add a setting that will allow the user to choose what window type they would like to play the game in. The three options we would like to add are Windowed Mode, Fullscreen Mode, and Borderless Windowed Mode.

These options should show up under the "Display" category on the settings page.

### Highlighted Mode

This is a simple toggle switch that switches the enemy sprite to the highlighted version of that sprite. This will be implemented specifically for enemy sprites, to make them easier to see on the black background.

The png of the highlighted sprite we currently have is ['']

### Final Small Changes

The final changes we want to make are just cosmetic changes to the settings page. Currently, the Music and Soud effects volume takes up a lot of space on the page. We want to make sure that the "BGM Volume" and "SFX Volume" words are subheaders so they appear smaller. As well as that, you can remove the percentage value for those sections, since the percentage value is pretty much unnecessary are this point.