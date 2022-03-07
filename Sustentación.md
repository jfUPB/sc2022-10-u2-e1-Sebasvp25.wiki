Desarrollo de la función getArray:

1. Para asignar el tamaño de parr fue con parr->size
2. Con el malloc se le asigna el espacio de memoria de parr en el heap
3. para realizar un recorrido al parr se genera un ciclo, con el cual en cada iteración realizada se debe ingresar el valor y guardarlo en su espacio correspondiente.

Desarrollo de la función arrayCommon

1. En el malloc determino el tamaño de arrOut el cual estará en arrOut->size
2. con un tipo int, se hace en un espacio de la memoria el cual tiene tamaño 0
3. Se realiza un ciclo para los elementos de arrIn1, donde cada elemento de este, se realiza otro ciclo para los elementos de arrIn2.
4. Para poder verificar si arrIn1 y arrIn2 son comunes, en los ciclos se hace una comparación.