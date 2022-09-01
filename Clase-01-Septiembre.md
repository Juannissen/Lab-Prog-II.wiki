# Clases Abstractas

### Utilidad:

La necesidad de tener una clase abstracta esta en cuando existen muchos métodos en una clase.

si yo nunca voy a necesitar herencia pero si voy a necesitar un método, esa clase será estática.
si yo nunca voy a necesitar instanciarlo pero si voy a necesitar herencia, esa clase será abstracta.

#Polimorfismo
el polimorfismo es necesario para tener 


Empleados[0]=new Empleado ("Gustavo", 20000);

Empleados[1]=new Empleado ("Federico", 20000);

Empleados[2]=new Empleado ("Antonio", 20000);

Empleados[3]=new Empleado ("Pedro", 20000);

Empleados[4]=new Jefe ("Walter", 70000);


### UPCASTING

Almacenar un objeto de tipos Jefes en un contenedor del tipo Empleado.
Como la clase extendida es almacenada en el contenedor de la clase superior, se denomina upcasting.
Este tipo de casting es posible por el principio de sustitución, porque un Jefe es siempre un Empleado.

### DOWNCASTING
Este tipo de casting NO es posible por el principio de sustitución, ya que si bien un Jefe es siempre un Empleado,
un Empleado no siempre es un Jefe.
Hay una forma de hacer posible esto, 


## Principio de sustitución:
Cada clase que hereda de otra puede usarse como su padre sin necesidad de conocer las diferencias entre ellas.

Sea ϕ(x) una propiedad comprobable acerca de los objetos x de tipo T. Entonces ϕ(y) debe ser verdad para los objetos y del tipo S donde S, es un subtipo de T.

