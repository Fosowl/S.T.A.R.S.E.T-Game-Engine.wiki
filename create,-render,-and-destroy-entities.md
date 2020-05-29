# Function that you can use to create render and destroy entities of the scene.

_note : function for rendering only have to use if you are not the using the default function to update the engine (_
`starset_update_engine`_) or if you you want the force the rendering of an entities._

### create entities and add it to the scene.

`entities_t *starset_entities_add(entities_t *entities_list
, char *source, char *name, sfBool fixed);`

### create entities from prefab

`entities_t *starset_entities_add_from_prefab(entities_t *entities_list
, sfSprite *prefab, char *name, sfBool fixed);`

### create a prefab

`sfSprite *starset_create_prefab(char *source);`

### add obstacle entities

`entities_t *starset_add_obstacle_entities(entities_t *entities_list
, sfVector2f spot, sfVector2f size);`

### render single entities

`void starset_entities_render_single(entities_t *copy, sfRenderWindow *window);`

### render every entities on the scene

`void starset_entities_render_all(entities_t *entities, sfRenderWindow *window);`

### destroy single entities

`entities_t *starset_entities_destroy(entities_t *entities, char *name);`

### destroy all entities

`void starset_entities_destroy_all(entities_t *entities);`

