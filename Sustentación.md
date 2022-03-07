Desarrollo de la función getArray:

1. Para asignar el tamaño de parr fue con parr->size
2. Con el malloc se le asigna el espacio de memoria de parr en el heap
3. para realizar un recorrido al parr se genera un ciclo, con el cual en cada iteración realizada se debe ingresar el valor y guardarlo en su espacio correspondiente.

Desarrollo de la función arrayCommon

1. En el malloc determino el tamaño de arrOut el cual estará en arrOut->size
2. con un tipo int, se hace en un espacio de la memoria el cual tiene tamaño 0
3. Se realiza un ciclo para los elementos de arrIn1, donde cada elemento de este, se realiza otro ciclo para los elementos de arrIn2.
4. Para poder verificar si arrIn1 y arrIn2 son comunes, en los ciclos se hace una comparación.
5. En caso de que no sean comunes, el ciclo continua, pero siendo el caso que estos arrIn sean comunes; se pasan a una comparación donde se verifique que no haya repetición en el arrOut. Si se llega a encontrar una repetición, el elemento se agrega del arrOut, donde aumenta de tamaño.
6. Dado el fin a todos los ciclos, se asigna el respectivo tamaño en arrOut->size, al igual que sea guarda el espacio de memoria para el arrOut.
7. Con realloc se cambia el espacio de memoria de por otro nuevo espacio de memoria, al ya uno tener un espacio reservado anteriormente.