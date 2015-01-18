# Desktop project
This package/project is given by default by libgdx and only contains one class (DesktopLauncher). The library supports launches for mobile and web, if we wanted to support this they could also have their own separate project, and this split allows for any platform specific code to remain separate, for example android notifications could go in an Android package if we wanted to support that platform.

Used to set the title, icons and size of the desktop window. Our TaxeGame is called from here in a LwjglApplication wrapper.


# LibGdx components
## Screens
Screens span the whole window, the current screen is set via TaxeGame, and this screen has a render() method which is called every frame. Our first screen, MainMenuScreen is very simple, two rectangles, one of them exits the game, the other changes the screen to GameScreen, which is the only screen used to play the game.

## Actors
Actors are the view components in libgdx. Which in our use case is mainly for buttons and images. Actors have built in functionality for handling clicks and mouse hover events which we have used.

## Stage
Actors are added to a Stage, which is stored in the GameScreen. Each passing frame calls GameScreen.render() which calls Stage.draw(). This then iterates through each actor stored in the stage container, and calls Actor.act(). The stage knows how much time has passed since the last frame, and passes this information on to the actors which can then use this to work out how much they should move by (if they happen to be moving).

# fvs.taxe
## TaxeGame
When TaxeGame is created then different fonts are created, SpriteBatch and ShapeRenderer initialised and the screen is set to the MainMenuScreen to which TaxeGame is passed as an argument.

## MainMenuScreen
This screen just displays Start game and Exit game buttons/rectangles. This screen is implemented without actors and stages. Everything is rendered solely using SpriteBatch and ShapeRenderer.
When Start game button is clicked then the screen is set to GameScreen.

## GameScreen
This is where all the magic happens. This screen is used for all of the game. In constructor all the skins, stages, dialogs, controllers etc are initialised.

The render function is responsible for rendering all of the not actor/stage related things and also calling the act and draw methods of the stage.


## fvs.taxe.actor
Our custom actors extend the Image class which is an actor itself. All our actors sizes and textures are set in these actors as well.
### StationActor and CollisionStationActor
Very straight-forward. In the constructor the constructor of Image is called with our desired texture. Listeners to StationActor are added in StationController for handling clicks and hovering.
### TrainActor
More complex custom actor. Constructor takes Train as an argument from where we get the paths to the left and right images of that train, these images are stored as Drawable in this class to enable the trains in the game to face either left or right.
Around the actor the bounds (as a Rectangle) are being constantly updated to enable collision detection.
This class is also responsible for knowing and updating the facing direction of the train.


## fvs.taxe.controller
### Context




