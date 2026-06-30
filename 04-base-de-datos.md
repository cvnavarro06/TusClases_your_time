# 04 - Modelo de Base de Datos

## Entidades principales

### Usuario
| Campo | Tipo | Notas |
|---|---|---|
| id | int (PK) | |
| nombre | string | |
| email | string | único |
| password_hash | string | |
| rol | enum | "alumno" / "profesor" / "admin" |
| email_validado | bool | para el flujo de validación de mail |
| fecha_creacion | datetime | |

### Profesor (extiende Usuario, o tabla aparte relacionada 1:1)
| Campo | Tipo | Notas |
|---|---|---|
| id | int (PK) | |
| usuario_id | FK Usuario | |
| descripcion | text | "data" que se ve en la card |
| foto_url | string | |

### Materia
| Campo | Tipo | Notas |
|---|---|---|
| id | int (PK) | |
| nombre | string | |

### ProfesorMateria (relación N:N)
| Campo | Tipo | Notas |
|---|---|---|
| profesor_id | FK | |
| materia_id | FK | |

### Disponibilidad
| Campo | Tipo | Notas |
|---|---|---|
| id | int (PK) | |
| profesor_id | FK | |
| fecha | date | |
| hora_inicio | time | |
| hora_fin | time | |
| reservado | bool | default false |

### Reserva
| Campo | Tipo | Notas |
|---|---|---|
| id | int (PK) | |
| alumno_id | FK Usuario | |
| profesor_id | FK Profesor | |
| materia_id | FK Materia | |
| disponibilidad_id | FK Disponibilidad | |
| estado | enum | "pendiente" / "confirmada" / "cancelada" |
| disclaimer_aceptado | bool | |
| fecha_creacion | datetime | |

## Relaciones
```
Usuario 1───1 Profesor
Profesor N───N Materia (vía ProfesorMateria)
Profesor 1───N Disponibilidad
Disponibilidad 1───1 Reserva (cuando se reserva)
Usuario(alumno) 1───N Reserva
```

## Notas de diseño
- Separar "Disponibilidad" de "Reserva" te permite manejar bien el caso de cancelación: el horario vuelve a estar libre, pero guardás el historial de la reserva cancelada.
- Si en el futuro agregás "clases para 2" (mencionado en Detalles de Clase), vas a necesitar que una Disponibilidad pueda tener más de un cupo (campo `cupos_totales` y `cupos_ocupados` en vez de un simple booleano `reservado`).
- Para arrancar simple, podés usar **SQLite** localmente (un solo archivo, cero configuración) y migrar a **PostgreSQL** cuando despliegues a producción. Usando SQLAlchemy como ORM, ese cambio es casi transparente.
