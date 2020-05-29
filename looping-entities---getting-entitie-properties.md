# looping entities and getting entitie propreties

### get single entities pointer

`entities_t *starset_entities_get_propreties(entities_t *entities, char *name);`

### loop entities one by one

`entities_t *starset_get_next(entities_t *entities, char *name);`

### get closest entities

`entities_t *starset_get_closest(entities_t *entities, char *name);`

### get distance between 2 entities

`int starset_get_distance(sfVector2f vector_1, sfVector2f vector_2);`

