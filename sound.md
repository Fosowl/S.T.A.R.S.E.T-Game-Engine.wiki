# add and set sound

### add new sound

`void starset_add_entities_sound(entities_t *entities, char *name
, char *sound_name, char *path)`

### play sound

`void starset_entities_play_sound(entities_t *entities, char *name
, char *sound_name, sfBool loop);`

### set sound volume

`void starset_set_sound_volume(entities_t *entities, char *name
, char *sound_name, int volume);`