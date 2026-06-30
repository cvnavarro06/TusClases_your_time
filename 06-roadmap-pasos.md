# 06 - Roadmap Paso a Paso

## Fase 0 — Definiciones previas (antes de escribir código)
- [ ] Responder las preguntas de `02-paginas-y-flujos.md` (signup, pagos, clases grupales, alcance del back office).
- [ ] Definir nombre del proyecto, dominio, paleta de colores definitiva y tipografía.
- [ ] Decidir hosting (ej: backend en Railway/Render, frontend en Vercel/Netlify, o todo en un VPS).

## Fase 1 — Setup del proyecto
- [ ] Crear repo Git con estructura `backend/` y `frontend/`.
- [ ] Backend: instalar FastAPI + dependencias (`requirements.txt`), levantar un endpoint `/health` de prueba.
- [ ] Frontend: crear `index.html` básico y verificar que pueda hacer un `fetch` exitoso al `/health` del backend (probar CORS).
- [ ] Configurar base de datos local (SQLite) y SQLAlchemy.

## Fase 2 — Modelo de datos y autenticación
- [ ] Crear modelos: Usuario, Profesor, Materia, Disponibilidad, Reserva (ver `04-base-de-datos.md`).
- [ ] Implementar `POST /auth/login` con JWT.
- [ ] Implementar hash de contraseñas.
- [ ] Implementar `POST /auth/recuperar-password` (puede ser un mock al principio, sin enviar mail real).
- [ ] Frontend: pantalla de Login conectada al endpoint real, guardando el token.

## Fase 3 — Páginas estáticas / informativas
- [ ] Maquetar Página Principal con navbar a las 4 secciones.
- [ ] Maquetar "Quienes Somos" (contenido estático).
- [ ] Maquetar "Detalles sobre la clase" (contenido estático).
- [ ] Aplicar estilos base (colores, tipografía, cards) consistentes con el mockup.

## Fase 4 — Flujo de Reservas (lo más complejo)
- [ ] Backend: endpoint `GET /profesores` con datos de prueba (seed).
- [ ] Backend: endpoint `GET /profesores/{id}/materias`.
- [ ] Backend: endpoint `GET /profesores/{id}/disponibilidad`.
- [ ] Frontend: pantalla "Reservas" listando profesores (cards).
- [ ] Frontend: pantalla "elegir materia".
- [ ] Frontend: pantalla "calendario" (integrar FullCalendar u otra librería).
- [ ] Frontend: pantalla "Disclaimer" con checkbox de aceptación.
- [ ] Backend: endpoint `POST /reservas` que valida disponibilidad y crea la reserva.
- [ ] Conectar todo el flujo end-to-end y probarlo manualmente.

## Fase 5 — Back Office del profesor
- [ ] Backend: endpoint `GET /profesores/{id}/agenda` (reservas confirmadas).
- [ ] Backend: endpoints para que el profesor cargue/elimine disponibilidad.
- [ ] Frontend: pantalla "Personal" con calendario del profesor logueado.
- [ ] Restringir acceso a esta sección solo a usuarios con rol "profesor".

## Fase 6 — Validación de mail y recuperación de contraseña reales
- [ ] Integrar un servicio de email (ej: SendGrid, Resend, o SMTP de Gmail para empezar).
- [ ] Implementar `POST /auth/validate-email` con código real enviado por mail.
- [ ] Implementar reseteo de contraseña completo (link con token de expiración).

## Fase 7 — Pulido y QA
- [ ] Revisar responsive (mobile/tablet).
- [ ] Manejo de errores en frontend (mensajes claros si falla un fetch).
- [ ] Validaciones de formularios (frontend y backend).
- [ ] Tests básicos del backend (pytest) para los endpoints críticos (login, reservas).
- [ ] Revisar políticas de cancelación reflejadas correctamente en el disclaimer y en la lógica del backend.

## Fase 8 — Deploy
- [ ] Variables de entorno (`.env`) para producción (DB, JWT secret, credenciales de mail).
- [ ] Deploy backend (Render/Railway) con PostgreSQL.
- [ ] Deploy frontend (Netlify/Vercel) o servirlo desde el mismo backend.
- [ ] Probar el flujo completo en producción.

## Fase 9 — Futuro / Nice to have
- [ ] Pasarela de pago integrada en la reserva.
- [ ] Panel de administración completo (alta de profesores, precios, reportes).
- [ ] Recordatorios automáticos de clases (email o WhatsApp).
- [ ] Sistema de reseñas/calificación de profesores.

---

### Sugerencia de orden de trabajo
Te recomiendo avanzar **vertical, no horizontal**: en vez de terminar todo el frontend y después todo el backend, completá un flujo entero (ej: Login) de punta a punta antes de pasar al siguiente. Esto te permite tener algo funcional rápido y detectar problemas de integración (CORS, formatos de datos, etc.) temprano.
