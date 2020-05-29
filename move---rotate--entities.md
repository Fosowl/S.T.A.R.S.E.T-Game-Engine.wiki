# moving entities on the scene

_you can teleport entities, make them move toward coordinate at a certain speed or move toward another entities or group of entities_

### teleport entities

`void starset_entities_teleport(entities_t *entities, char *name
, float x, float y);`

### move entities toward a point

`void starset_entities_move(entities_t *entities, char *name, float x, float y);`


### move entities to another

`void starset_entities_move_to_other(entities_t *entities, char *first
, char *second);`

### move entities from an angle

`void starset_move_from_angle(entities_t *entities, char *name, float angle
, int speed);`

### rotate entities

`float starset_entities_rotate_to(entities_t *entitie, char *name
, sfVector2f target);`

### rotate entities toward another

`float starset_entitites_rotate_to_other(entities_t *entitie, char *name
, char *name_other);`
