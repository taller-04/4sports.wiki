<html><head></head><body><h1>torneo-app — Documento del equipo</h1>
<blockquote>
<p>Este documento resume todo lo que necesitas saber sobre el proyecto: qué estamos construyendo, cómo está organizado técnicamente, cómo trabajamos en equipo y qué hace cada quien. Léelo completo antes de escribir tu primera línea de código.</p>
</blockquote>
<hr>
<h2>1. ¿Qué es torneo-app?</h2>
<p>Una plataforma para gestionar torneos y ligas deportivas. Está dirigida a tres tipos de usuarios:</p>
<ul>
<li><strong>Organizadores / dueños de liga</strong> — crean y administran torneos, equipos, partidos y resultados.</li>
<li><strong>Entrenadores / capitanes de equipo</strong> — gestionan su plantilla y participan en torneos.</li>
<li><strong>Jugadores libres</strong> — buscan equipos para unirse y siguen sus partidos y estadísticas.</li>
</ul>
<p>La referencia más cercana en el mercado es <a href="https://sportwey.com">Sportwey</a>, pero nuestro enfoque tiene diferencias clave: somos multideporte desde el inicio y ponemos especial énfasis en la experiencia del jugador que busca equipo.</p>
<hr>
<h2>2. Stack tecnológico</h2>
<h3>Monorepo</h3>
<ul>
<li><strong>Turborepo</strong> para gestión del monorepo</li>
<li><strong>Bun</strong> como runtime y gestor de paquetes (workspaces nativos)</li>
</ul>
<h3>Backend (<code>apps/api</code>)</h3>
<ul>
<li><strong>Bun + ElysiaJS</strong> — API REST + WebSockets para marcador en vivo</li>
<li><strong>Drizzle ORM</strong> sobre PostgreSQL</li>
<li><strong>Redis</strong> para sesiones, caché y rate limiting</li>
<li><strong>Deploy:</strong> Railway (producción) / servidor propio (staging y desarrollo)</li>
</ul>
<h3>Web (<code>apps/web</code>)</h3>
<ul>
<li><strong>Next.js 14+</strong> con App Router</li>
<li><strong>Zustand</strong> para estado global de UI</li>
<li><strong>React Query (TanStack Query)</strong> para datos del servidor</li>
<li><strong>Deploy:</strong> Cloudflare Pages</li>
</ul>
<h3>Mobile (<code>apps/mobile</code>)</h3>
<ul>
<li><strong>React Native + Expo</strong> con Expo Router</li>
<li><strong>Zustand + React Query</strong> (mismo patrón que web)</li>
<li><strong>Firebase FCM</strong> para notificaciones push</li>
</ul>
<h3>Infraestructura y servicios</h3>

Servicio | Uso
-- | --
Cloudflare CDN + WAF | Protección y distribución de la web
Cloudflare R2 | Almacenamiento de imágenes, logos y PDFs
PostgreSQL | Base de datos principal
Redis | Sesiones, caché, rate limiting
Firebase FCM | Notificaciones push a mobile
GitHub Actions | CI/CD — lint y build en cada PR


<hr>
<h2>9. Cómo arrancar (Hito 0)</h2>
<p>Cuando Alexis tenga el repo inicial listo, cada integrante debe:</p>
<ol>
<li>Clonar el repositorio: <code>git clone &lt;url&gt;</code></li>
<li>Instalar dependencias: <code>bun install</code></li>
<li>Copiar variables de entorno: <code>cp .env.example .env</code> y llenar los valores</li>
<li>Correr todo en desarrollo: <code>bun dev</code> (Turborepo levanta API, web y mobile en paralelo)</li>
<li>Verificar que todo compila sin errores</li>
</ol>
<p>Si algo no funciona en tu máquina, abre un issue en GitHub antes de modificar la configuración por tu cuenta.</p>
<hr>
<blockquote>
<p>Documento generado en la fase de planeación del proyecto. Actualizar cuando cambien decisiones técnicas importantes.</p>
</blockquote></body></html># torneo-app — Documento del equipo

> Este documento resume todo lo que necesitas saber sobre el proyecto: qué estamos construyendo, cómo está organizado técnicamente, cómo trabajamos en equipo y qué hace cada quien. Léelo completo antes de escribir tu primera línea de código.

---

## 1. ¿Qué es torneo-app?

Una plataforma para gestionar torneos y ligas deportivas. Está dirigida a tres tipos de usuarios:

- **Organizadores / dueños de liga** — crean y administran torneos, equipos, partidos y resultados.
- **Entrenadores / capitanes de equipo** — gestionan su plantilla y participan en torneos.
- **Jugadores libres** — buscan equipos para unirse y siguen sus partidos y estadísticas.

La referencia más cercana en el mercado es [[Sportwey](https://sportwey.com/)](https://sportwey.com), pero nuestro enfoque tiene diferencias clave: somos multideporte desde el inicio y ponemos especial énfasis en la experiencia del jugador que busca equipo.

---

## 2. Stack tecnológico

### Monorepo
- **Turborepo** para gestión del monorepo
- **Bun** como runtime y gestor de paquetes (workspaces nativos)

### Backend (`apps/api`)
- **Bun + ElysiaJS** — API REST + WebSockets para marcador en vivo
- **Drizzle ORM** sobre PostgreSQL
- **Redis** para sesiones, caché y rate limiting
- **Deploy:** Railway (producción) / servidor propio (staging y desarrollo)

### Web (`apps/web`)
- **Next.js 14+** con App Router
- **Zustand** para estado global de UI
- **React Query (TanStack Query)** para datos del servidor
- **Deploy:** Cloudflare Pages

### Mobile (`apps/mobile`)
- **React Native + Expo** con Expo Router
- **Zustand + React Query** (mismo patrón que web)
- **Firebase FCM** para notificaciones push

### Infraestructura y servicios
| Servicio | Uso |
|---|---|
| Cloudflare CDN + WAF | Protección y distribución de la web |
| Cloudflare R2 | Almacenamiento de imágenes, logos y PDFs |
| PostgreSQL | Base de datos principal |
| Redis | Sesiones, caché, rate limiting |
| Firebase FCM | Notificaciones push a mobile |
| GitHub Actions | CI/CD — lint y build en cada PR |

---

## 3. Estructura del monorepo

```
torneo-app/
├── apps/
│   ├── mobile/        # React Native + Expo (iOS y Android)
│   ├── web/           # Next.js (dashboard de organizadores)
│   └── api/           # Bun + ElysiaJS (API REST + WebSockets)
├── packages/
│   ├── types/         # Tipos TypeScript compartidos (Tournament, Team, Match, Player, User...)
│   ├── utils/         # Helpers comunes, validaciones Zod, cálculo de standings
│   ├── ui/            # Componentes base compartidos (Button, Card, Avatar, Badge, Scorecard)
│   └── config/        # ESLint, TypeScript, Prettier, Tailwind base, env schema
├── turbo.json
├── bun.lockb
├── package.json
└── .env.example
```

> **Regla importante:** si algo puede vivir en `packages/`, vive ahí. No dupliques lógica entre `apps/`.

---

## 4. Arquitectura de la API

La API sigue una arquitectura limpia por capas. Cada módulo tiene la misma estructura:

```
apps/api/src/
├── modules/
│   ├── auth/
│   │   ├── auth.routes.ts       # Definición de endpoints (Elysia)
│   │   ├── auth.service.ts      # Lógica de negocio
│   │   ├── auth.repository.ts   # Acceso a base de datos (Drizzle)
│   │   └── auth.schema.ts       # Validaciones (Typebox / Zod)
│   ├── tournaments/
│   ├── teams/
│   ├── matches/
│   └── players/
├── shared/
│   ├── middleware/              # Auth, rate limit, error handler
│   ├── db/                      # Conexión a PostgreSQL y Redis
│   └── types/                   # Tipos internos de la API
└── index.ts                     # Entry point
```

**No mezcles capas.** Las rutas solo llaman a servicios. Los servicios contienen la lógica de negocio y llaman a repositorios. Los repositorios solo hablan con la base de datos.

---

## 5. Hitos del proyecto

El proyecto avanza por **hitos**, no por sprints. Un hito se considera terminado cuando la funcionalidad descrita funciona de punta a punta. No hay fechas fijas — cada quien avanza según su disponibilidad.

```
Hito 0 → Hito 1 → Hito 2 → Hito 3 ★MVP → Hito 4 → Hito 5
```

### Hito 0 — Base del monorepo y CI/CD
> Meta: cualquiera del equipo puede clonar el repo y correr todo con un comando.

- Monorepo con Turborepo + Bun workspaces configurado
- ESLint, Prettier, TypeScript base en `packages/config`
- API esqueleto corriendo en Railway
- Web y mobile con pantalla inicial desplegada
- PostgreSQL + Redis conectados con Drizzle
- GitHub Actions: lint + build en cada PR

### Hito 1 — Autenticación y roles
> Meta: un usuario puede registrarse, iniciar sesión y ver su dashboard según su rol.

- Registro con email + contraseña
- Login con JWT + refresh token en Redis
- Roles: organizador, entrenador, jugador
- Perfil básico por rol (foto, nombre, deporte)
- Flujo completo en mobile y web

### Hito 2 — Torneos y equipos
> Meta: un organizador puede crear un torneo, inscribir equipos y generar el calendario.

- Crear torneo (nombre, deporte, fechas, formato)
- Crear equipo y asignar jugadores
- Inscripción de equipos a torneo
- Generación de jornadas (manual)
- Subida de logo de equipo/torneo a R2
- Listado público de torneos activos

### Hito 3 — Partidos y resultados ⭐ MVP
> Meta: puedes mostrar un torneo real funcionando de punta a punta a un usuario.

- Registrar resultado de partido
- Tabla de posiciones automática
- Goleadores y estadísticas básicas por jugador
- Push notification al cargar resultado (FCM)
- Vista pública del torneo (sin login requerido)
- Consulta de partidos y resultados en mobile

### Hito 4 — Jugadores buscan equipos
> Meta: un jugador libre puede encontrar y unirse a un equipo desde la app.

- Búsqueda de equipos por deporte y zona
- Solicitud de ingreso a equipo
- Aceptar / rechazar solicitudes
- Notificación al capitán de nueva solicitud

### Hito 5 — Pulido y lanzamiento beta
> Meta: beta cerrada con usuarios reales probando torneos completos.

- WebSockets para marcador en vivo
- Error tracking con Sentry (plan gratuito)
- Build de producción en App Store y Play Store
- Landing page pública del producto

---

## 6. División del equipo

### Alexis — Tech lead · Backend core · Arquitectura
**Responsabilidades:**
- Crear y mantener el monorepo: estructura, reglas de ramas y configuración de CI
- Schema de base de datos y migraciones con Drizzle
- Definir la arquitectura de la API: carpetas, capas, contratos e interfaces
- Implementar los módulos más críticos: auth, permisos, lógica de torneo y standings
- Revisar todo PR antes de que entre a `main` — es el filtro de calidad del proyecto
- Configurar Railway, Cloudflare, R2 y variables de entorno

### Josue — Backend support · Rutas y CRUD
**Responsabilidades:**
- Implementar rutas CRUD de módulos secundarios (equipos, jugadores, partidos)
- Conectar rutas con los servicios y repositorios que Alexis define
- Validaciones con Elysia + Typebox en los endpoints que implemente
- Aprender el flujo de PRs desde el Hito 0 y seguirlo sin excepción

> **Nota para Josue:** el Hito 0 es el momento de familiarizarte con Git, las convenciones de commits y el proceso de PRs. Si tienes dudas, pregunta antes de hacer push.

### Garib — Frontend lead · Web + Mobile
**Responsabilidades:**
- Pantallas principales en web: dashboard de organizador, vista de torneo, resultados
- Pantallas principales en mobile: home, torneo, perfil de jugador
- Construir y mantener el paquete `packages/ui/` (componentes base que Ivan también usa)
- Definir los design tokens: colores, tipografía, espaciados — un sistema consistente, no decisiones ad-hoc por pantalla

> **Nota para Garib:** tienes la mejor visión de diseño del equipo y eso es valioso. El reto es canalizarlo en código limpio y consistente. Todo lo que construyas en `ui/` lo van a usar los demás — trata ese paquete como un producto dentro del producto.

### Ivan — Frontend support · UI secundaria
**Responsabilidades:**
- Pantallas de menor complejidad: listado de torneos, búsqueda, onboarding
- Assets visuales: íconos, ilustraciones, estados vacíos, skeletons de carga
- Usar los componentes de `packages/ui/` que Garib construya — no crear componentes propios sin coordinarlo primero

> **Nota para Ivan:** antes de crear cualquier componente nuevo, revisa si ya existe en `packages/ui/`. Si no existe y crees que debería, habla con Garib primero.

---

## 7. Reglas de trabajo en equipo

Estas reglas no son opcionales. El CI/CD las hace cumplir automáticamente donde puede, y Alexis las revisa en code review donde no.

### Ramas

```
main        ← producción. Nadie hace push directo aquí.
dev         ← integración. Aquí se mezclan las features terminadas.
feat/nombre ← tu trabajo del día. Ejemplo: feat/auth-login, feat/team-crud
fix/nombre  ← correcciones. Ejemplo: fix/standings-calculation
```

### Commits

Usamos **Conventional Commits**. El formato es:

```
tipo: descripción corta en presente

feat: add tournament creation endpoint
fix: correct standings calculation on draw
chore: update drizzle to v0.30
refactor: extract match service from route handler
```

Tipos válidos: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`. Si tu commit no sigue este formato, el CI lo rechaza automáticamente.

**Un commit = un cambio.** No hagas commits de 800 líneas con "varios cambios". Si trabajaste en tres cosas, haz tres commits.

### Pull Requests

- Todo cambio entra por PR a `dev` — nunca directamente.
- Todo PR debe tener una descripción que explique qué hace y cómo probarlo.
- Sin descripción, no se revisa.
- Necesitas al menos 1 aprobación para hacer merge.
- El CI debe pasar (lint + build) antes de que se pueda aprobar.

### Variables de entorno

- Nunca subas un archivo `.env` al repositorio.
- Usa `.env.example` con los nombres de las variables (sin valores) para documentar qué se necesita.
- Si agregas una variable nueva, actualiza `.env.example` en el mismo PR.

---

## 8. Herramientas del equipo

| Herramienta | Uso |
|---|---|
| GitHub | Repositorio y PRs |
| GitHub Actions | CI/CD automático |
| Railway | Deploy del API en producción |
| Linear o Notion | Tablero de tareas por hito (Kanban: To Do / In Progress / Done) |
| Discord o similar | Comunicación del equipo |

---

## 9. Cómo arrancar (Hito 0)

Cuando Alexis tenga el repo inicial listo, cada integrante debe:

1. Clonar el repositorio: `git clone <url>`
2. Instalar dependencias: `bun install`
3. Copiar variables de entorno: `cp .env.example .env` y llenar los valores
4. Correr todo en desarrollo: `bun dev` (Turborepo levanta API, web y mobile en paralelo)
5. Verificar que todo compila sin errores

Si algo no funciona en tu máquina, abre un issue en GitHub antes de modificar la configuración por tu cuenta.

---

> Documento generado en la fase de planeación del proyecto. Actualizar cuando cambien decisiones técnicas importantes.