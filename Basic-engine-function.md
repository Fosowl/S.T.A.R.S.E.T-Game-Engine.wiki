# Basic function to know

_general function use to set and run the engine_

### set the window

_this function is use to create and return a new window._

`sfRenderWindow *starset_set_window(sfVector2u size, char *name
, int fps);`

**parameter**

`sfVector2u size` : size of the window.

`char *name` : name to give to your window.

`fps` : frame rate limit in fps (frame per second).

### check if window is being close

_this function should be put in while of the scene loop, it check if the game is being quit._

`sfBool starset_running(sfRenderWindow *window, sfEvent *event);`

**parameter :**

`sfRenderWindow *window` : game window.

`sfEvent *event` : the sfEvent of your game.

### Update the engine

_the core function of the engine, update the collision, render the entities, handle the animation
, play the sound with binaural effect, call the component_

`int starset_update_engine(entities_t *entities, sfRenderWindow *window
, sfImage *image);`

**parameter**

`entities_t *entities` : the entities chain list.

`sfRenderWindow *window` : the game window.

`sfImage *image` : sfImage of your background image, allow you to know the terrain the "player" is walking on
, put NULL if no using.

### set background image

_set background image for the scene_

`entities_t *starset_set_background(entities_t *list, char *path);`

**parameter**

`entities_t *list` : the chain of all entities on the scene.

`char *path` : path to the texture

