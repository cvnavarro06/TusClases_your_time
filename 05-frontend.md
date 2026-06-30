# 05 - Frontend

## Estructura de carpetas sugerida

```
frontend/
├── index.html              # Login
├── pages/
│   ├── principal.html
│   ├── quienes-somos.html
│   ├── detalles-clase.html
│   ├── reservas.html
│   ├── tus-clases-materia.html
│   ├── tus-clases-calendario.html
│   ├── disclaimer.html
│   └── personal.html       # back office
├── css/
│   ├── base.css            # variables, reset, tipografía
│   ├── componentes.css     # botones, cards, navbar
│   └── paginas.css         # estilos específicos por página
├── js/
│   ├── api.js              # funciones fetch centralizadas (apiGet, apiPost, etc.)
│   ├── auth.js             # login, guardar/leer token, logout
│   ├── reservas.js         # lógica de la pantalla de reservas
│   ├── calendario.js       # render del calendario y selección de horarios
│   └── personal.js         # lógica del back office
└── assets/
    └── img/
```

## Buenas prácticas
- **`api.js` centralizado**: todas las llamadas a la API pasan por funciones reutilizables que ya agregan el header de Authorization (token JWT), manejan errores y parsean JSON. Evita repetir código de `fetch` en cada página.

```js
// api.js (ejemplo)
const BASE_URL = "http://localhost:8000";

async function apiRequest(path, method = "GET", body = null) {
  const token = localStorage.getItem("token");
  const res = await fetch(`${BASE_URL}${path}`, {
    method,
    headers: {
      "Content-Type": "application/json",
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
    },
    body: body ? JSON.stringify(body) : null,
  });
  if (!res.ok) throw new Error(`Error ${res.status}`);
  return res.json();
}
```

- **Guardar el token**: `localStorage` es suficiente para un proyecto de este tamaño (considerar cookies httpOnly más adelante si la seguridad es crítica).
- **Diseño visual**: el mockup usa un color celeste/turquesa como acento sobre fondo blanco, con cards de bordes redondeados. Mantené esa paleta simple: 1 color principal, blancos/grises neutros, tipografía sans-serif legible (ej. Inter, Poppins).
- **Componentización manual**: aunque sea HTML plano, repetí un mismo patrón de "card" y "navbar" en todas las páginas para consistencia (podés usar un `template` HTML que insertes con JS, o simplemente copiar el bloque y mantenerlo igual).
- **Calendario**: no hace falta programarlo desde cero. Considerá usar una librería liviana como [FullCalendar](https://fullcalendar.io/) (JS puro, gratis para uso básico) para la vista de "Tus clases" tanto del lado alumno como profesor.
- **Responsive**: el mockup es desktop, pero pensá mobile-first o al menos agregá media queries básicas, ya que probablemente los alumnos reserven desde el celular.

## Flujo de datos típico (ejemplo: Reservas)
1. Usuario entra a `reservas.html`.
2. JS llama `apiRequest("/profesores")` → pinta las cards de profesores.
3. Click en profesor → guarda `profesor_id` en `sessionStorage` → redirige a `tus-clases-materia.html`.
4. Esa página llama `apiRequest("/profesores/{id}/materias")` → pinta el select.
5. Usuario elige materia → redirige a `tus-clases-calendario.html`.
6. Llama `apiRequest("/profesores/{id}/disponibilidad")` → pinta el calendario.
7. Usuario elige horario y click en "Reservar" → redirige a `disclaimer.html`.
8. Usuario acepta → `apiRequest("/reservas", "POST", {...})` → confirma reserva → muestra mensaje de éxito.
