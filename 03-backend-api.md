# 03 - Backend / API

## Recomendación de framework
**FastAPI** es la opción recomendada sobre Flask para este proyecto porque:
- Genera documentación automática (Swagger) en `/docs`, muy útil para probar la API mientras desarrollás el front.
- Validación de datos integrada con Pydantic (menos bugs).
- Soporte nativo de async (útil si después agregás notificaciones por mail, etc.).

Si ya tenés experiencia con Flask y preferís ese camino, también es totalmente válido para este alcance.

## Estructura de carpetas sugerida

```
backend/
├── app/
│   ├── main.py              # entrypoint FastAPI
│   ├── models.py            # modelos de DB (SQLAlchemy)
│   ├── schemas.py           # schemas Pydantic (request/response)
│   ├── database.py          # conexión a la DB
│   ├── auth.py              # login, JWT, hashing de password
│   ├── routers/
│   │   ├── auth.py
│   │   ├── profesores.py
│   │   ├── reservas.py
│   │   └── contenido.py     # quienes somos / detalles clase
│   └── services/
│       └── email_service.py # envío de mails (validación, recuperación)
├── requirements.txt
└── tests/
```

## Endpoints principales

### Auth
- `POST /auth/login` → recibe usuario/contraseña, devuelve JWT.
- `POST /auth/recuperar-password` → envía mail con link/código de reseteo.
- `POST /auth/reset-password` → setea nueva contraseña.
- `POST /auth/validate-email` → valida el código enviado al mail.

### Contenido estático
- `GET /contenido/quienes-somos`
- `GET /contenido/detalles-clase`

(Estos pueden ser directamente texto fijo en el frontend si no necesitás editarlos desde un panel; no es obligatorio que vivan en backend.)

### Profesores / Reservas
- `GET /profesores` → lista de profesores disponibles.
- `GET /profesores/{id}` → detalle (incluye materias que dicta).
- `GET /profesores/{id}/disponibilidad` → horarios libres.
- `POST /profesores/{id}/disponibilidad` → (solo profesor) agrega horario disponible.
- `DELETE /profesores/{id}/disponibilidad/{slot_id}` → (solo profesor) elimina horario.
- `POST /reservas` → crea una reserva (alumno_id, profesor_id, materia, horario).
- `GET /reservas/mias` → reservas del usuario logueado (alumno).
- `GET /profesores/{id}/agenda` → reservas confirmadas del profesor (vista back office).
- `DELETE /reservas/{id}` → cancelar reserva (respetando la política del disclaimer).

## Seguridad
- Hashear contraseñas con `bcrypt` (librería `passlib`).
- JWT para sesiones (librería `python-jose` o `pyjwt`).
- Middleware de autorización: distinguir rutas que requieren login, y rutas que requieren rol "profesor".
- CORS configurado para permitir el dominio del frontend.

## Librerías Python sugeridas
```
fastapi
uvicorn
sqlalchemy
pydantic
passlib[bcrypt]
python-jose
python-dotenv
requests          # para servicios externos (email, integraciones)
```
