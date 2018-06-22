Se generan todas las funcionalidades necesarias para cerrar el workflow completo de crear un reclamo, poder resolverlo y que el cliente pueda ver los estados por los que pasa su reclamo.
Adicionalmente se le da la opcion al cliente de Re-abrir el reclamo si asi lo desea en caso de que no se haya resuelto.

### Features disponibles

- Crear un reclamo de luminaria
- Ver un reclamo creado
- Ver número de reclamo
- Validaciones en todos los formularios
- Buscar reclamo por número de reclamo
- Ver mis reclamos
- Ver todos los reclamos del barrio (No solo los del usuario). Se distingue cada reclamo con un icono diferente.
- Sign up y Logueo (auth0) (logeo automático con gmail, sign up y logeo con cualquier otra cuenta y contraseña)
- Restricción de rutas para usuarios registrados
- Seguridad en rutas de la API con envío de token. (spring security)
- Se generan los logs de un estado de un reclamo
- Bloqueo de rutas dependiendo de los roles que tenga el usuario
- Enviar alertas por email cada vez que el reclamo cambia de estado
- El administrador puede: 
1. Crear cuadrillas y/o recursos varios
2. Puede ver todas las cuadrillas creadas
3. Puede asignar una cuadrilla a un reclamo (solo backend)
4. Puede dar por concluido un reclamo (solo backend)

### Features Nuevos
- Ver estado por los que pasa el reclamo.
- Re-abrir un reclamo.

Administrador:
- Crear y eliminar cuadrillas
- Buscar y asignar reclamos a las cuadrillas para ser resueltos.
- Finalizar un reclamo que tenia asignado una cuadrilla.


