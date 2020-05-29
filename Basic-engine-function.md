# Basic function to know

_general function use to set and run the engine_

### set the window

`sfRenderWindow *starset_set_window(sfVector2u size, char *name
, int fps);`

### check if window is being close

`sfBool starset_running(sfRenderWindow *window, sfEvent *event);`

### Update the engine

`int starset_update_engine(entities_t *entities, sfRenderWindow *window
, sfImage *image);`

### set background image

`entities_t *starset_set_background(entities_t *list, char *path);`

