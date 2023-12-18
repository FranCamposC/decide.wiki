# Proceso de Gestión de Incidencias

## Definición de Incidencia
La incidencia se refiere a cualquier evento o situación que afecta negativamente al desarrollo, implementación o funcionamiento del software, requiriendo atención para su resolución.

## Tipos de Incidencias

### Tipo Incremento
Estas incidencias se centran en los incrementos funcionales durante el desarrollo del proyecto. Por ejemplo, la implementación de la funcionalidad de censo por Excel. Debe crearse una incidencia por cada módulo de Django afectado por el incremento.

Ejemplo: `Incremento-Censo_por_excel(Booth)`

### Tipo Error
Estas incidencias no están relacionadas con el código, sino con el proyecto en sí. Generalmente, tendrán pasos específicos para su solución, que se comentarán en la incidencia.

Ejemplo: `Error-Despliegue_Docker`

### Tipo Bug
Estas incidencias se detectan cuando, después de fusionar los cambios a la rama principal, se encuentra algún bug en esta.

Ejemplo: `Bug-XXXXX`

Todas las incidencias deben clasificarse en diferentes prioridades (baja, media y alta) según la importancia de resolverlas en un breve período de tiempo.

## Método de Resolución de Incidencia

### Estados de la Incidencia
1. **Detectada**
2. **En Resolución**
3. **Cerrada**

### GitHub Project
Se utilizará GitHub Project, con cada columna representando un estado de incidencia.

### Pasos para Resolver Incidencias

#### Incremento:
1. Análisis de módulos afectados por el incremento.
2. Creación de incidencias individuales.
3. Iniciar la funcionalidad y pasar a "En Resolución".
4. Agregar descripciones detalladas en la incidencia.
5. Al fusionar en la rama principal, cambiar el estado a "Cerrada".

#### Error:
1. Detectar el error.
2. Crear incidencia con pasos para solucionar.
3. Mantener en estado "Detectada".

#### Bug:
1. Detectar el bug.
2. Crear incidencia.
3. Crear una rama hotfix para la solución.
4. Al iniciar la resolución, cambiar a "En Proceso".
5. Al fusionar la solución, cambiar a "Cerrada".
