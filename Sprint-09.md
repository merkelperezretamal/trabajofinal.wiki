Reunión de planificación día: 09/08/2021, 18hs

Inicio del sprint: 10/08/2021

Finalización del sprint: 20/08/2021

Scrums diarios: martes y jueves 18 hs (30 min.)

## Milestone (Sprint 09) ## 
* ISSUE #1: Alta Usuario
* ISSUE #2: Baja Usuario
* ISSUE #3: Modificación Usuario
* ISSUE #51: Técnica Motor
> Reemplazar en Motor la variable modelo (String) por tipoModelo (enum).
* ISSUE #49: Técnica Mantenimiento
> Agregar en Mantenimiento enum en tipoMantenimiento para elegir el tipoModelo del Motor.
> Filtrar tipos de Mantenimiento según el Motor en Repositorio de Mantenimiento.
* ISSUE #50: Técnica Carga Diaria
> Reemplazar código por fecha, agregar horas y quitar caudal diario.
> Simplificar los atributos visibles en la interface.
* ISSUE #52: Técnica Compresor
> En la vista de ordenes (layout ppal) agregar Horas y sacar motor / compresor.
* ISSUE #53: Técnica Orden
> En la vista de ordenes (layout ppal) ocultar Motor y Compresor. Agregado de Metodo para retornar al punto anterior luego de realizar una nueva orden o visualizar una en particular. 

## Scrums diarios ##
Martes 10: 
* ¿Qué hicimos? Implementacion de Issue Técnica #50 (Carga Diaria), la cual modifica nuevas vistas para los layouts de carga y listado. Simplificación en el nombre de atributos mediante el uso de anotaciones.
* ¿Qué vamos a hacer en los próximos días? Reemplazar en Motor la variable modelo (String) por tipoModelo (enum) y actualizar el paquete de Motor con respecto a esos cambios. Modificar el ETipoMantenimiento y el método nuevaOrden de Motor para los nuevos modelos de Motor.
* ¿Algo impide que realicemos la tarea? No.

Jueves 12: 
* ¿Qué hicimos? Reemplazamos en Motor la variable modelo (String) por tipoModelo (enum) y actualizamos el paquete de Motor con respecto a esos cambios. Modificamos el ETipoMantenimiento y el método nuevaOrden de Motor para los nuevos modelos de Motor.
* ¿Qué vamos a hacer en los próximos días? Vamos a filtrar tipos de Mantenimiento según el Motor/Compresor en Repositorio de Mantenimiento.
* ¿Algo impide que realicemos la tarea? No

Martes 17: 
* ¿Qué hicimos? Intentamos filtrar tipos de Mantenimiento segun el Motor/Compresor en Repositorio Mantenimiento pero no lo pudimos resolver.
* ¿Qué vamos a hacer en los próximos días? En Motor y Compresor modificar la vista de ordenes e intentar resolver el punto anterior. Cambiar llave primaria y titulo de Carga Diaria.
* ¿Algo impide que realicemos la tarea? Si, no podemos resolver las querys.

Jueves 19: 
* ¿Qué hicimos? Se modifican las vistas de ordenes dentro de Motor y Comrpesor. Agregado de Metodo para retornar al punto anterior luego de cargar una orden. Refactor de Carga Diaria para una vista mas precisa del Layout. Cambio de llave primaria y titulo de Carga Diaria.
* ¿Qué vamos a hacer en los próximos días? Intentamos filtrar tipos de Mantenimiento segun el Motor/Compresor en Repositorio Mantenimiento pero no lo pudimos resolver. 
* ¿Algo impide que realicemos la tarea? Se detectan trabas a la hora de implementar los querys de filtrado. Referenciamos sobre modelos anteriores pero no logramos que funcione.  

## Revision ##
Avanzamos sobre el re-diseño de las clases principales del proyecto, tales como Motor / Compresor / Equipo. 
## Retrospectiva ##
### Bien ###
Mantuvimos las buenas practicas de trabajo grupales con respecto al re-diseño de un problema que se presentó, dividiendo tareas y objetivos. 
### A mejorar ###
Horas de dedicación al proyecto. Compromiso en puntos que deben resolverse a la brevedad. 
### Problemas ###
Se retrasa la finalización de las ISSUES: ISSUE #1, ISSUE #2, ISSUE #3 e ISSUE #49. 
