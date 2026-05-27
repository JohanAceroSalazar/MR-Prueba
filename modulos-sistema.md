# Modulos del Sistema de Gestion de Horarios SENA

Este documento describe los modulos principales del sistema de gestion de horarios. Los modulos se basan en las entidades identificadas en los modelos de datos revisados y se complementan con dos modulos transversales: auditoria y reportes.

## 1. Modulo de Instructores

El modulo de instructores permite administrar la informacion de los docentes o formadores que participan en la programacion academica.

### Para que sirve

Sirve para registrar, consultar, actualizar y controlar los datos de los instructores disponibles para asignacion de horarios.

### Informacion que gestiona

- Identificacion del instructor.
- Nombre completo.
- Correo electronico.
- Telefono.
- Tipo de vinculacion o contrato.
- Areas de especialidad.
- Estado del instructor: activo o inactivo.

### Funciones principales

- Crear nuevos instructores.
- Editar informacion de instructores existentes.
- Consultar instructores por nombre, documento, correo o especialidad.
- Activar o desactivar instructores.
- Validar disponibilidad del instructor antes de asignarlo a un horario.

### Relacion con otros modulos

Este modulo se relaciona principalmente con el modulo de programacion de horarios, porque cada horario debe tener un instructor asignado.

## 2. Modulo de Ambientes o Aulas

El modulo de ambientes permite administrar los espacios fisicos o virtuales donde se desarrollan las clases o sesiones de formacion.

### Para que sirve

Sirve para controlar la disponibilidad y caracteristicas de los ambientes de formacion, como salones, laboratorios, talleres o aulas virtuales.

### Informacion que gestiona

- Codigo del ambiente.
- Nombre del ambiente.
- Ubicacion.
- Capacidad.
- Tipo de ambiente.
- Equipamiento disponible.
- Estado: activo o inactivo.

### Funciones principales

- Registrar ambientes de formacion.
- Editar datos de los ambientes.
- Consultar ambientes disponibles.
- Filtrar ambientes por capacidad, ubicacion o tipo.
- Evitar la asignacion de ambientes inactivos.
- Apoyar la deteccion de cruces de horario en un mismo ambiente.

### Relacion con otros modulos

Se relaciona con el modulo de programacion de horarios, ya que cada horario necesita un ambiente asignado.

## 3. Modulo de Grupos de Formacion

El modulo de grupos de formacion permite administrar las fichas, grupos o conjuntos de aprendices que reciben formacion.

### Para que sirve

Sirve para registrar y controlar los grupos que seran programados en los horarios academicos.

### Informacion que gestiona

- Codigo del grupo o ficha.
- Nombre del grupo.
- Programa de formacion.
- Cantidad de aprendices.
- Fecha de inicio.
- Fecha de finalizacion.
- Estado: activo o inactivo.

### Funciones principales

- Crear grupos de formacion.
- Editar informacion del grupo.
- Consultar grupos por codigo, nombre o programa.
- Activar o desactivar grupos.
- Asociar grupos a horarios.
- Evitar cruces de horario para un mismo grupo.

### Relacion con otros modulos

Se relaciona con el modulo de programacion de horarios, porque cada horario debe estar asociado a un grupo de formacion.

## 4. Modulo de Franjas Horarias

El modulo de franjas horarias permite definir los bloques de tiempo en los que se pueden programar clases o sesiones.

### Para que sirve

Sirve para organizar los horarios disponibles de forma estructurada, evitando que cada programacion tenga que definir manualmente sus horas desde cero.

### Informacion que gestiona

- Dia de la semana.
- Hora de inicio.
- Hora de finalizacion.
- Estado de la franja horaria.

### Funciones principales

- Crear franjas horarias.
- Editar horas de inicio y fin.
- Consultar franjas disponibles.
- Activar o desactivar franjas.
- Servir como base para la programacion de horarios.

### Relacion con otros modulos

Se relaciona directamente con el modulo de programacion de horarios, ya que un horario puede usar una franja horaria para definir cuando ocurre la sesion.

## 5. Modulo de Programacion de Horarios

El modulo de programacion de horarios es el modulo central del sistema. Permite crear la asignacion entre instructor, ambiente, grupo de formacion y franja horaria.

### Para que sirve

Sirve para construir y administrar el horario academico, evitando conflictos entre instructores, ambientes y grupos.

### Informacion que gestiona

- Instructor asignado.
- Ambiente o aula asignada.
- Grupo de formacion asignado.
- Franja horaria.
- Dia o fecha de la sesion.
- Estado del horario: programado, cancelado o finalizado.
- Fechas de creacion y actualizacion.

### Funciones principales

- Crear horarios.
- Editar horarios existentes.
- Cancelar horarios.
- Consultar horarios por instructor, ambiente, grupo o fecha.
- Validar cruces de horario.
- Validar disponibilidad de instructores.
- Validar disponibilidad de ambientes.
- Validar disponibilidad de grupos.

### Reglas importantes

- Un instructor no debe tener dos horarios al mismo tiempo.
- Un ambiente no debe estar asignado a dos grupos al mismo tiempo.
- Un grupo no debe tener dos sesiones simultaneas.
- No se deben asignar horarios a instructores, ambientes o grupos inactivos.

### Relacion con otros modulos

Este modulo se conecta con instructores, ambientes, grupos de formacion, franjas horarias, observaciones, auditoria y reportes.

## 6. Modulo de Observaciones

El modulo de observaciones permite registrar notas, novedades o comentarios relacionados con un horario.

### Para que sirve

Sirve para dejar evidencia de situaciones importantes asociadas a una programacion, como cambios, novedades, cancelaciones, recomendaciones o alertas.

### Informacion que gestiona

- Horario relacionado.
- Autor de la observacion.
- Texto o descripcion de la observacion.
- Tipo o severidad.
- Fecha de creacion.

### Funciones principales

- Crear observaciones asociadas a un horario.
- Consultar observaciones de un horario.
- Clasificar observaciones por tipo o severidad.
- Registrar novedades operativas.
- Apoyar el seguimiento academico y administrativo.

### Relacion con otros modulos

Se relaciona principalmente con el modulo de programacion de horarios, ya que las observaciones se registran sobre un horario especifico.

## 7. Modulo de Auditoria

El modulo de auditoria permite registrar las acciones importantes realizadas dentro del sistema.

### Para que sirve

Sirve para tener trazabilidad sobre los cambios hechos en la informacion del sistema. Permite saber quien realizo una accion, cuando la hizo y que informacion fue afectada.

### Informacion que gestiona

- Usuario que realizo la accion.
- Modulo afectado.
- Entidad afectada.
- Identificador del registro modificado.
- Tipo de accion: crear, actualizar, eliminar, activar, desactivar o cancelar.
- Fecha y hora de la accion.
- Datos anteriores y datos nuevos cuando aplique.

### Funciones principales

- Registrar cambios importantes del sistema.
- Consultar historial de acciones.
- Filtrar auditorias por usuario, fecha, modulo o accion.
- Apoyar procesos de control interno.
- Facilitar revision de errores o cambios no autorizados.

### Ejemplos de acciones auditables

- Creacion de un instructor.
- Modificacion de un ambiente.
- Cancelacion de un horario.
- Desactivacion de un grupo.
- Creacion de una observacion.

### Relacion con otros modulos

Es un modulo transversal. Puede registrar acciones realizadas en instructores, ambientes, grupos, franjas horarias, horarios y observaciones.

## 8. Modulo de Reportes

El modulo de reportes permite generar informacion resumida y organizada a partir de los datos registrados en el sistema.

### Para que sirve

Sirve para apoyar la toma de decisiones mediante consultas, listados, exportaciones y estadisticas sobre la programacion academica.

### Informacion que puede mostrar

- Horarios por instructor.
- Horarios por ambiente.
- Horarios por grupo de formacion.
- Ambientes mas utilizados.
- Instructores con mayor carga horaria.
- Horarios cancelados.
- Observaciones registradas.
- Cruces o conflictos detectados.

### Funciones principales

- Generar reportes filtrados por fecha.
- Generar reportes por instructor, ambiente o grupo.
- Exportar informacion a PDF o Excel.
- Consultar resumen de carga academica.
- Consultar disponibilidad de ambientes.
- Apoyar seguimiento administrativo y academico.

### Relacion con otros modulos

Este modulo consulta informacion de los demas modulos, especialmente programacion de horarios, instructores, ambientes, grupos y observaciones.

## Resumen General de Modulos

| Numero | Modulo | Proposito principal |
|---|---|---|
| 1 | Instructores | Administrar docentes o formadores |
| 2 | Ambientes o aulas | Administrar espacios de formacion |
| 3 | Grupos de formacion | Administrar fichas o grupos de aprendices |
| 4 | Franjas horarias | Definir bloques de tiempo disponibles |
| 5 | Programacion de horarios | Asignar instructor, ambiente, grupo y tiempo |
| 6 | Observaciones | Registrar novedades sobre horarios |
| 7 | Auditoria | Registrar trazabilidad de acciones |
| 8 | Reportes | Generar consultas, resumenes y exportaciones |

## Relaciones Generales

```text
instructor 1:N schedule
room/classroom 1:N schedule
training_group 1:N schedule
time_slot 1:N schedule
schedule 1:N observation
audit_log N:1 user/action/entity
report consulta datos de los demas modulos
```

El modulo de programacion de horarios funciona como el centro del sistema, porque conecta instructores, ambientes, grupos y franjas horarias. Los modulos de auditoria y reportes son transversales: no reemplazan a las entidades principales, sino que apoyan el control, seguimiento y analisis de la informacion.
