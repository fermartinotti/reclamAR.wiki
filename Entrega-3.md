En esta entrega nos enfocamos a la seguridad del sitio. Solo los usuarios que estén registrados en el sistema pueden dar de alta un reclamo. Se aseguraron las rutas de la API (Auth0 + Springsecurity)

## Features

### Features Nuevos
- Sign up y Logueo (auth0):
- Logeo automático con gmail
- Sign up y logeo con cualquier otra cuenta y contraseña
- Restricción de rutas para usuarios registrados
- Seguridad en rutas de la API con envío de token. (spring security)
- General los logs de un estado de un reclamo

## Casos de uso
### Ingresar a la app y loguearse.

- Seleccionar botón log in, que se encuentra en el ángulo superior derecho de la pantalla.

Si selecciona:

  - Sign up: Deberán ingresar un usuario y contraseña, para poder ingresar al sistema. Si los datos son correctos 
la página los redireccionará a la pantalla principal, en caso contrario se un cartel indicando el error.

  - Log in: Esta opción es para los usuarios ya registrados. Deberán ingresar su usuario y contraseña.

Una vez que se ingresa el usuario ya puede realizar todas las operaciones disponibles.

### Diagrama de casos de uso
![casos de uso](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%203/caso%20de%20uso%20entrega%203.png)
