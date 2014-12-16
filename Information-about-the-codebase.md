## ScreenAdapter.render()
This method is called every frame, so be very careful about creating new actors in this frame, (you may end up adding hundreds of actors to the stage per second!

## Actor Actions
Actors can have an action, move/scale/rotate, these actions have duriations, here is a good tutorial:

http://www.gamefromscratch.com/post/2013/12/09/LibGDX-Tutorial-9-Scene2D-Part-2-Actions.aspx

## Anonymous Actors
When using a font or shape renderer, you can add it to an actor, this way you get control of it's z-indexing (based on when it's added to the stage)

    stage.addActor(new Actor() {
        @Override
        public void draw(SpriteBatch batch, float arg1) {
            batch.end();
            shapeRenderer.begin(ShapeType.FilledRectangle);
            shapeRenderer.setColor(Color.RED);
            shapeRenderer.filledRect(0, 0, 300, 20);
            shapeRenderer.end();
            batch.begin();
        }
    });

## Dialog Windows
Here's a good tutorial for dialog windows:

https://www.youtube.com/watch?v=fxkuHa9FmGw

## Java Pair class
Java seems to have some notion of a Tuple class called Pair<T,U> but we can't rely on users to have the Java package install which it resides in so we've made our own Generic Tuple class in Util