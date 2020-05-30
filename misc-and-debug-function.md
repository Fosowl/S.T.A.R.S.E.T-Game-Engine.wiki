# function for debug + misc function

### debug entities by showing info in in the terminal.

_debug think like speed, mass, number of component for a single entities._

`void starset_debug_log(entities_t *entities, char *name);`

**parameter**

`entities_t *entities`: the chain list of the entities on the scene.

`char *name`: the name of the entities you want to get debug information about.

### reset value after amount of time

_reset value after a delay, you probably won't need this._

`void starset_reset_value(float *value, float timeout, float reset);`

**parameter**

`float *value`: the float variable to reset after a delay.

`float timeout`: the timeout in millisecond

`float reset` : the new value assigned after the timeout delay.

### give random spawn point

_return a random spot point between 4 coordinate_

`sfVector2f starset_random_spot(int nb_1, int nb_2, int nb_3, int nb_4);`

**parameter**

`int nb_1`: x minimum coordinate 

`int nb_2`: x maximum coordinate 

`int nb_3`: y minimum coordinate 

`int nb_4`: y maximum coordinate 
