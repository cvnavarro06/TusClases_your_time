# 01 - Arquitectura General

## Diagrama conceptual

```
[Navegador del usuario]
        |
        v
[Frontend: HTML/CSS/JS]
        |  (fetch / AJAX, JSON)
        v
[Backend API: Python (FastAPI/Flask)]
        |
        v
[Base de datos: PostgreSQL/SQLite]
        |
        v
[Servicio de Email: para validación de mail / recuperar contraseña]
```

## Por qué esta arquitectura
- Separar **frontend estático** (HTML/CSS/JS) del **backend** permite escalar y mantener cada parte de forma independiente.
- El backend en Python expone una **API REST** (JSON) que el frontend consume.
- Mencionás que el "service" del front capaz lo hagan con `requests` de Python: esto tiene sentido si en algún punto necesitás un script intermedio (por ejemplo, un BFF "Backend for Frontend" o tareas de scraping/integración), pero el flujo principal de la web (usuario hace click → pide datos) debe ser JS (`fetch`) llamando directo a tu API. `requests` se reserva para:
  - Scripts internos (ej: notificarte por Telegram/Slack cuando hay una reserva nueva)
  - Tests automatizados del backend
  - Integraciones con servicios externos (pasarela de pago, email, etc.)

## Componentes principales

### 1. Frontend (cliente)
- Páginas estáticas (HTML) + CSS para estilos + JS para interactividad y llamadas a la API.
- Maneja: login, navegación entre páginas, mostrar calendario, formularios de reserva.

### 2. Backend (servidor)
- API REST en Python.
- Maneja: autenticación, lógica de reservas, disponibilidad de profesores, CRUD de usuarios/clases.

### 3. Base de datos
- Persiste usuarios, profesores, clases, horarios, reservas.

### 4. Autenticación
- Login con usuario/contraseña.
- Tokens (JWT) para mantener sesión en el frontend.
- Flujo de recuperación de contraseña vía email.
- Flujo opcional de validación de mail con código (visto en el mockup).

### 5. Notificaciones (futuro)
- Email de confirmación de reserva.
- Recordatorios de clase.

## Entornos recomendados
- **Desarrollo**: SQLite + servidor local (uvicorn/flask run).
- **Producción**: PostgreSQL + hosting (Render, Railway, Fly.io, o VPS) + frontend servido como estático (Netlify/Vercel o el mismo backend sirviendo los archivos).
