# Entrega 1
Se trató de generar el ciclo completo al generar un reclamo como usuario de la aplicación ya logueado. Se desarrollaron las funcionalidades necesarias para poder generar cualquier tipo de reclamo por completo y obtener un feedback mínimo del mismo. 

## Features

### Features disponibles
- Crear un reclamo de luminaria

### Features nuevos
- Crear diferentes tipos de reclamos:
   - Luminaria
   - Bacheo
   - Arboleda
   - Semáforos

- Ver un reclamo creado
- Ver numero de reclamo
- Se agregan spinners para mejorar UX del usuario al crear los reclamos
- validaciones en todos los formularios

## Casos de uso
### crear un reclamo de cualquier tipo
- Se selecciona el tipo de reclamo que se quiera crear. (Arboleda, Bacheo, Luminaria, Semáforo)
- Marcamos en el mapa interactivo el lugar del incidente
- Seleccionamos cuál es el problema específico de tu reclamo (en caso de ser necesario) y completamos un detalle comentando cuál es el problema.
- Creamos el reclamo.  
![spinner](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%201/spinner.png)
- Si el usuario no completó todos los campos necesarios para generar un reclamo nuevo se lo notifica a través de un alert.  
![alert](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%201/alert.png?raw=true)
- Si se completan todos los campos se abre un dialog confirmando su reclamo informando número de reclamo y link que te lleva al reclamo nuevo para poder ver su estado.  
![dlgo-succes](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%201/dlg%20succes.png)
- en caso de que el servidor este caído o exista algún otro tipo de problema que no sea por falla del usuario se lo notifica al usuario y se le pide que reintente.  
![dlg-error](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%201/dlg%20error.png)

## UML
![uml](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%201/uml%202.png)