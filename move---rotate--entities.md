# moving entities on the scene

_you can teleport entities, make them move toward coordinate at a certain speed or move toward another entities or group of entities_

### teleport entities

_teleport an entities on the scene._

`void starset_entities_teleport(entities_t *entities, char *name
, float x, float y);`

**parameter**

`entities_t *entities` : chain list of all entities on the scene.

`char *name` : the name of the entities to teleport.

`float x` : x coordinate to teleport the entities to.

`float x` : y coordinate to teleport the entities to.

### move entities toward a point

_move entities at a certain speed toward a point._

_! the default speed for an entitie is 2 you can change this value by using_`starset_entities_get_propreties(..parameter..)->speed = new_speed`

`void starset_entities_move(entities_t *entities, char *name, float x, float y);`

**parameter**

`entities_t *entities` : chain list of all entities on the scene.

`char *name` : the name of the entities to move.

`float x` : x coordinate to move the entities to.

`float x` : y coordinate to move the entities to.

### move entities to another

_move an entities to another._

`void starset_entities_move_to_other(entities_t *entities, char *first
, char *second);`

**move an entities to another**

`entities_t *entities` : chain list of all entities on the scene.

`char *name` : the name of the entities to move to the other.

`char *second` : the name of the target entities to move to.

### move entities from an angle

_move an entities by following a constant angle._

`void starset_move_from_angle(entities_t *entities, char *name, float angle
, int speed);`

**parameter**

`entities_t *entities` : chain list of all entities on the scene.

`char *name` : the name of the entities to move from an angle.

`float angle` : the angle to move the entities with.

`int speed` : the moving speed.

### rotate entities

_rotate entities toward x,y coordinate._

`float starset_entities_rotate_to(entities_t *entities, char *name
, sfVector2f target);`

**parameter**

`entities_t *entitie` : chain list of all entities on the scene.

`char *name` : name of the entitie to rotate.

`sfVector2f target`: coordinate of the point we want to rotate to.

### rotate entities toward another

_rotate entities toward another entities._

`float starset_entitites_rotate_to_other(entities_t *entitie, char *name
, char *name_other);`

**parameter**

`entities_t *entitie` : chain list of all entities on the scene.

`char *name` : name of the entitie to rotate toward the other.

`char *name_other` : name of the entitie to rotate toward.
