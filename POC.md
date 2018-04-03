# Prueba de concepto
Para la prueba de concepto se trata de crear un tipo de reclamo especifico completando un formulario con diferentes tipos de inputs, y seleccionar el origen del reclamo en un mapa. Luego se envia ese reclamo por HTTP Request al servidor para que este lo almacene. (En lo posible debería devolver el nº de reclamo generado)

# Precondiciones
Se crea un usuario al levantar el servidor por primera vez que es el usuario que siempre va a estar logeado a la hora de crear el reclamo. Para realizar eso se creo un "SecurityService" Que simplemente devuelve un usuario logeado.
Para simplificar el poc por el momento se usa una base de datos en memoria a forma de prueba.

# Arquitectura 
### Servidor
![Diagrama de la arquitectura del servidor](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/Arquitectura%20Servidor.png)
### Cliente
![Diagrama de la arquitectura del cliente](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/Arquitectura%20Cliente.png)

# APIRest
Se le pega a la API desde la siguiente URL: http://localhost:8080/api/rest
Los metodos con los que cuenta la api son los siguientes

```java
	@GET
	@Path("/usuarios")
	@Produces(MediaType.APPLICATION_JSON)
	Response usuarios();

	@GET
	@Path("/reclamos")
	@Produces(MediaType.APPLICATION_JSON)
	Response reclamos();
	
	@POST
	@Path("/reclamos")
	@Produces(MediaType.APPLICATION_JSON)
	Response agregarReclamo(Reclamo reclamo);
	
	@GET
	@Path("/reclamos/{id}")
	@Produces(MediaType.APPLICATION_JSON)
	Response getReclamoById(@PathParam("id") Long id);	
```
