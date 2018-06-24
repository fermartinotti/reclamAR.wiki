Se generan todas las funcionalidades necesarias para cerrar el workflow completo de crear un reclamo, poder resolverlo y que el cliente pueda ver los estados por los que pasa su reclamo.
Adicionalmente se le da la opcion al cliente de Re-abrir el reclamo si asi lo desea en caso de que no se haya resuelto.

### Features disponibles

- Crear un reclamo
- Ver un reclamo creado
- Ver número de reclamo
- Validaciones en todos los formularios
- Buscar reclamo por número de reclamo
- Ver mis reclamos
- Ver todos los reclamos cargados en el sistema (No solo los del usuario). Se distingue cada reclamo con un icono diferente.
- Sign up y Logueo (auth0) (logeo automático con gmail, sign up y logeo con cualquier otra cuenta y contraseña)
- Restricción de rutas para usuarios registrados
- Seguridad en rutas de la API con envío de token. (spring security)
- Se generan los logs de un estado de un reclamo
- Bloqueo de rutas dependiendo de los roles que tenga el usuario
- Enviar alertas por e-mail cada vez que el reclamo cambia de estado
- Se puede re-abrir un reclamo

- El administrador puede: 
1. Crear cuadrillas
2. Puede ver todas las cuadrillas creadas
3. Puede buscar las cuadrillas por dirección
4. Puede asignar una cuadrilla a un reclamo
5. Puede dar por concluido un reclamo
6. Puede eliminar una cuadrilla (solo lo puede hacer si la cuadrilla NO está asignada a un reclamo)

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






