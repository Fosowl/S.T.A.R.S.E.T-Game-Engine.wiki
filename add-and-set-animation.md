# add, set and destroy animation the easy way.

### create a new animation

`void starset_add_animation(entities_t *entities, char *e_name, char *a_name
, sfVector2u size);`

### add animation key

`void starset_add_animation_key(entities_t *entities, char *e_name
, char *a_name, sfVector2f keyframe);`

### play an animation

`int starset_play_animation(entities_t *entitie, char *e_name
, char *a_name, int fps);`