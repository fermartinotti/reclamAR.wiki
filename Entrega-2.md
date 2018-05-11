Se trató de solucionar todos los issues con los que contaba el sistema. También se creó desde 0 la web para mejorar la UX. Se revisaron temas de implementación y se eliminaron todos los componentes de front que repetían código y se generaron componentes reutilizables. Se agregaron validaciones server-side. Se solucionaron los issues marcados en el github.

## Features

### Features disponibles
- Crear un reclamo de luminaria
- Ver un reclamo creado
- Ver número de reclamo
- Se agregan spinners para mejorar UX del usuario al crear los reclamos
- validaciones en todos los formularios

### Features Modificados
- Crear diferentes tipos de reclamos:
   - Luminaria
   - Bacheo
   - Arboleda
   - Semáforos

Al crear cualquier tipo de reclamo se agregó un alert para notificar si ya tiene reclamos creados, que solo prosiga en caso de querer crear uno distinto.

### Features Nuevos
- Buscar reclamo por número de reclamo
- Ver mis reclamos
- Ver todos los reclamos del barrio (No solo los del usuario). Se distingue cada reclamo con un icono diferente.

### Diagrama de casos de uso
![casos de uso](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%202/caso%20de%20uso.png)
### UML
![uml](https://github.com/fermartinotti/reclamAR/blob/master/frontend/src/assets/entrega%202/uml%20entrega%202.png)

