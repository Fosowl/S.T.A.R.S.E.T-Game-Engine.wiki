# function for debug + misc function

### debug entities by showing info in in the terminal.

`void starset_debug_log(entities_t *entities, char *name);`

### reset value after amount of time

`void starset_reset_value(float *value, float timeout, float reset);`

### give random spawn point

`sfVector2f starset_random_spot(int nb_1, int nb_2, int nb_3, int nb_4);`