# 00 - Overview del Proyecto

## Qué es
Una plataforma web para que usuarios reserven clases personalizadas con profesores, gestionando disponibilidad, calendario y datos del alumno/profesor. Incluye un "back office" simple para que el profesor administre su calendario.

## Interpretación del mockup
Basado en el wireframe (`your_time_TC.pdf`), las pantallas identificadas son:

1. **Login** (Usuario/Contraseña + "Recuperar contraseña") → opcionalmente redirige a un flujo de **validación de mail** (código enviado por email).
2. **Página Principal**: hub con accesos a:
   - Quienes Somos
   - Reservas
   - Personal
   - Detalles sobre la clase
   - Back office (acceso para profesores)
3. **Quienes Somos**: misión, objetivos, enfoque (contenido estático).
4. **Detalles Clase**: modalidades, formas de trabajo, personalización, clases grupales, etc. (contenido estático).
5. **Reservas**: lista de "Profesores disponibles" (cards con foto/data) → click lleva a:
   - **Tus clases** (elegir materia que el profesor dicta)
   - **Tus clases** (calendario con horarios disponibles) → botón Reservar/Volver
   - **Disclaimer** (políticas de cancelación) → Aceptar
6. **Personal / Back office**: el profesor ve su propio calendario y gestiona sus "Tus clases" (horarios que dio/agenda).

## Roles de usuario
- **Alumno**: navega, se loguea, reserva clases.
- **Profesor**: accede a Back Office, gestiona su calendario/disponibilidad.
- (Opcional a futuro) **Admin**: gestiona profesores, precios, etc.

## Stack definido
- **Backend**: Python (FastAPI o Flask recomendado — ver `03-backend-api.md`)
- **Frontend**: HTML + CSS + JavaScript (vanilla o con un framework liviano)
- **Comunicación Front→Back**: fetch/AJAX desde JS; si se arma un "service" intermedio en Python, se usa `requests` para llamar a la API
- **Base de datos**: a definir (recomendado: PostgreSQL o SQLite para empezar)

## Archivos de este roadmap
- `00-overview.md` → este archivo
- `01-arquitectura.md` → arquitectura general del sistema
- `02-paginas-y-flujos.md` → detalle de cada pantalla y flujo de navegación
- `03-backend-api.md` → diseño del backend y endpoints
- `04-base-de-datos.md` → modelo de datos
- `05-frontend.md` → estructura del frontend
- `06-roadmap-pasos.md` → plan de trabajo paso a paso (sprints)
