# 02 - Páginas y Flujos de Navegación

## Mapa de navegación (según mockup)

```
Login ──(opcional)──> Validación de mail
  |
  v
Página Principal
  ├── Quienes Somos
  ├── Detalles sobre la clase
  ├── Reservas
  │     └── Profesores disponibles (cards)
  │           └── Tus clases (elegir materia)
  │                 └── Tus clases (calendario con horarios)
  │                       └── Disclaimer (aceptar políticas)
  │                             └── Confirmación de reserva
  └── Personal (back office, solo profesores)
        └── [Nombre del profesor] + Calendario
              └── Tus clases (calendario con horarios propios)
```

## Detalle por pantalla

### 1. Login
- Campos: usuario, contraseña.
- Link "Recuperar contraseña".
- Opcional: si el usuario no validó su mail, redirige a pantalla de "código enviado al mail".
- Acción: POST `/auth/login` → devuelve token.

### 2. Validación de mail (opcional)
- Muestra "mail validado en la db" / "se envió un código de validación".
- Input para ingresar el código recibido.
- Acción: POST `/auth/validate-email`.

### 3. Página Principal
- Navbar/menú con 4 botones: Quienes Somos, Reservas, Personal, Detalles sobre la clase.
- Acceso a Back Office (si el usuario logueado es profesor/admin).

### 4. Quienes Somos
- Contenido estático: misión, objetivos, enfoque.
- No requiere backend (o un simple endpoint GET de contenido si querés hacerlo editable).

### 5. Detalles sobre la clase
- Contenido estático: modalidades, formas de trabajo, personalización, clases para 2, etc.
- Misma lógica que "Quienes Somos".

### 6. Reservas
- Lista de profesores disponibles (cards con foto/nombre/"data").
- Click en un profesor → pasa a elegir materia.
- Acción: GET `/profesores` (lista) y GET `/profesores/{id}` (detalle).

### 7. Tus clases — Elegir materia
- Select/dropdown con las materias que ese profesor dicta.
- Acción: GET `/profesores/{id}/materias`.

### 8. Tus clases — Calendario con horarios
- Vista de calendario mostrando horarios disponibles del profesor elegido.
- Botones: Reservar / Volver.
- Acción: GET `/profesores/{id}/disponibilidad`.

### 9. Disclaimer
- Texto de políticas (cancelación, personalización de clase).
- Checkbox "Aceptar".
- Acción: POST `/reservas` (crea la reserva) una vez aceptado.

### 10. Personal (Back Office del profesor)
- Vista con nombre del profesor logueado y su calendario.
- Acción: GET `/profesores/{id}/agenda`.

### 11. Tus clases (vista profesor)
- Calendario con los horarios que el profesor ya tiene cargados/reservados.
- Acciones: el profesor puede agregar/eliminar disponibilidad.
- Acción: POST/DELETE `/profesores/{id}/disponibilidad`.

## Preguntas a definir antes de codear
1. ¿El registro de usuarios (alumnos) es libre (sign-up) o los das de alta vos? El mockup solo muestra login, no signup.
2. ¿Los profesores se cargan manualmente (admin) o se registran ellos mismos?
3. ¿Hay pago online o la reserva es solo "agendar" y se cobra aparte?
4. ¿Una clase es 1 a 1 o puede ser grupal ("clases para 2")? Esto afecta el modelo de datos de reservas.
5. ¿El "Back office" es una sección distinta para profesores, o un panel de administración completo (gestionar profesores, precios, etc.)?
