En esta entrega nos enfocamos a terminar lo que nos quedó pendiente de la entrega 3 (logueo usuario/administrador), y en dividir las funcionalidades. El usuario "Operador", va a poder ingresar su reclamo y van a poder
darle un seguimiento. Con respecto al usuario "Administrador", actualmente puede ver todos los reclamos informados en el sistema, crear cuadrillas, etc.

## Features

### Features disponibles

- Crear un reclamo de luminaria
- Ver un reclamo creado
- Ver número de reclamo
- Se agregan spinners para mejorar UX del usuario al crear los reclamos
- Validaciones en todos los formularios
- Buscar reclamo por número de reclamo
- Ver mis reclamos
- Ver todos los reclamos del barrio (No solo los del usuario). Se distingue cada reclamo con un icono diferente.
- Sign up y Logueo (auth0) (logeo automático con gmail, sign up y logeo con cualquier otra cuenta y contraseña)
- Restricción de rutas para usuarios registrados
- Seguridad en rutas de la API con envío de token. (spring security)
- Se generan los logs de un estado de un reclamo


### Features Nuevos

- Bloqueo de rutas dependiendo de los roles que tenga el usuario
- Enviar alertas por email cada vez que el reclamo cambia de estado
- El administrador puede: 
1. Crear cuadrillas y/o recursos varios
2. Puede ver todas las cuadrillas creadas
3. Puede asignar una cuadrilla a un reclamo (solo backend)
4. Puede dar por concluido un reclamo (solo backend)

### Features Pendientes

- Hacer la vista de la asignación de cuadrilla
- Hacer la vista de la conclusión del reclamo
- Mejorar la vista de crear cuadrilla

## Casos de uso
### Ingresar a la app y loguearse.

En el caso que se logue o registre como un usuario operador, va a tener las mismas funcionalidades que las anteriores entregas

Si se loguean como Administrador, cuyo usuario y contraseña es:
- user: administrador@reclamar.com.ar
- pass: Reclamar1

Lo que podrá hacer este usuario con privilegios será:

- Ver todos los reclamos. Si selecciona esta opción en el angulo superior izquierdo de la pantalla, podrá ver todos 
los reclamos creados en el sistema

- Panel de Administrador. Esta opción se encuentra a la derecha de "Ver todos los reclamos", si seleccionamos esta opción se podrán 
crear cuadrillas, en las que se podrán especificar un nombre y la cantidad de trabajadores que va a tener la misma.


### Diagrama de casos de uso
![casos de uso]

>> Se va a ver cdo mergiemos a master

(https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%204/caso%20de%20uso%20entrega%204.png)


