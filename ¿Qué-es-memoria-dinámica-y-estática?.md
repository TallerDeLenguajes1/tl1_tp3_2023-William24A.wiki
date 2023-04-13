## Memoria dinámica
Esta memoria se puede reservar mientras estemos usando el programa, su principal beneficio es que se puede adaptar el tamaño. El uso de la memoria dinámica es cuando no conocemos cuantos datos vamos a tratar.
## Memoria estática
Esta memoria es la que reservamos al momento de declarar una variable, no se puede modificar durante el proceso del programa.

### Diferencias
Como ya dijimos las principales diferencias están en la manera en que se reserva memoria, mientras que la dinámica se reserva durante la ejecución del programa, la estática se reserva cuando se declaran las variables.
Otra diferencia es donde se almacena esa variable, la dinámica se almacena es el head y en caso de C el programador debe encargase de limpiar esta reserva de memoria, la estática se almacena en el stack y esta se libera cuando finaliza el programa. 
### Casos en los cuales es mejor usar una que la otra  
La memoria dinámica es mejor usarla cuando no se este seguro de cuanta memoria se necesita, esta se usa mas en reserva de memoria para datos de tipo lista o algún otro definido por el programador.
La memoria estática se la usa cuando se sabe cuantos valores vas a necesitar.



   