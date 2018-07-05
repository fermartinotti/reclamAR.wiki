Se generan todas las funcionalidades necesarias para cerrar el workflow completo de crear un reclamo, poder resolverlo y que el cliente pueda ver los estados por los que pasa su reclamo.
Adicionalmente se le da la opcion al cliente de Re-abrir el reclamo si asi lo desea en caso de que no se haya resuelto.

## Features

### Features Nuevos
- Asignar una cuadrilla a un reclamo
- Finalizar un reclamo (Usuario Admin)
- Borrar una cuadrilla (solo lo puede hacer si la cuadrilla NO está asignada a un reclamo) <Usuario Admin>
- Ver estado por los que pasa el reclamo.
- Re-abrir un reclamo
- Calificar sitio (solo backend)

### Features Pendientes

- Calificar la resolución de un reclamo (Frontend)

## Casos de uso

### Ingresar a la app y loguearse.

En el caso que se logue o registre como un usuario operador, va a tener las mismas funcionalidades que las anteriores entregas, a la que se le suma la opción de "reabrir reclamo". Esta opción se encuentra, seleccionando el reclamo, que ya se encuentra finalizado, en la solapa "Mis reclamos". Se debe ingresar el motivo por el cual se reabre dicho reclamo y presionar el botón de reabrir.

Si se loguean como Administrador, cuyo usuario y contraseña es:
- user: administrador@reclamar.com.ar
- pass: Reclamar1

Se le suman las siguientes funcionalidades:

- Asignar reclamo a cuadrilla: Para hacer esto se debe crear una cuadrilla, y luego ingresar a la misma como muestra la siguiente imagen:

![](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%205/seleccionar%20cuadrilla.png)

Una vez dentro de la cuadrilla, se debe seleccionar la fecha tentativa de resolución del reclamo y posteriormente seleccionar el reclamo que se desea solucionar (botón asignar, como muestra la imagen).

![](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%205/seleccionar%20fecha.png)

- Finalizar reclamo: Para finalizar el reclamo, basta con solo presionar el botón "Finalizar" que se encuentra al lado derecho del reclamo que se encuentra en la sección "Reclamos asignados"

- Borrar cuadrilla: Para borrar la cuadrilla, se debe seleccionar el botón que se encuentra en el ángulo inferior derecho que dice "Eliminar cuadrilla". Para que esta acción se pueda llevar a cabo, la cuadrilla no tiene que tener reclamos asignados

![](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%205/todo.PNG)


- Reabrir reclamo: Esta opción se encuentra dentro de la solapa "Ver mis reclamos", ingresando al reclamo que se quiere reabrir. Para ello, debe seleccionar el motivo por el cual se reabre el reclamo y posteriormente seleccionar el botón "re abrir"

![](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%205/reabrir%20reclamo.PNG)

## Diagrama de Casos de uso
![casos de uso](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/caso%20de%20uso%20entrega%205.png)



