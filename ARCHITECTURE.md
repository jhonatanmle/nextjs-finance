# Arquitectura de _nextjs-finance_

Este documento resume cómo está organizada la aplicación, qué responsabilidades tiene cada capa y qué patrones se repiten al implementar nuevas funciones. El objetivo es contar con una guía rápida para navegar el código y extenderlo de forma consistente.

## Visión general

- Aplicación construida con **Next.js 15** usando el **App Router**. Se combinan componentes de servidor (para fetching con Supabase y caching) y componentes cliente (interacción, formularios y navegación).
- Integra **Supabase** como backend principal: autenticación, base de datos Postgres y RPC. Las credenciales son leídas vía variables de entorno y se usan tanto en middleware como en server actions.
- El dominio se divide en **módulos de features** (finance, dashboard, goals, bank, etc.) con sus propias APIs, mappers, esquemas y componentes.
- Los componentes reusables y utilidades se concentran en la carpeta `shared`, mientras que el diseño usa **Tailwind CSS v4**, Radix UI y utilidades de Shadcn (tanstack table, datepickers, etc.).
- El estado global se limita a escenarios específicos (p.ej. `zustand` para el modal de transacciones) y el resto de datos se obtiene directamente en el servidor con `cache`, `Suspense` y `revalidatePath`.

## Stack técnico clave

- **Next.js 15 / React 19** con server actions, Suspense y `cache`.
- **Supabase** (`@supabase/ssr` y `@supabase/supabase-js`) para auth y persistencia.
- **React Hook Form + Zod + @hookform/resolvers** para formularios tipados.
- **TanStack Table**, **Recharts**, **Radix UI**, **Sonner**, **lucide-react** para UI y visualizaciones.
- **Zustand** para estado puntual en cliente, **date-fns** para manipular fechas, **Tailwind Merge** para utilidades de estilos.

## Organización de carpetas

```text
src/
├── app/                 # Rutas App Router (layout, páginas, API routes)
│   ├── (auth)/sign-in   # Flujo de autenticación pública
│   ├── home/            # Área autenticada (dashboard, transactions, etc.)
│   ├── api/             # Endpoints internos (ej. auth callback)
│   └── globals.css      # Estilos globales
├── features/            # Dominios verticales (finance, goals, bank, ...)
│   └── <feature>/
│       ├── *.api.ts     # Acceso a Supabase para la feature
│       ├── *.schemas.ts # Validaciones con Zod
│       ├── mappers/     # Adaptadores DB -> UI y viceversa
│       ├── components/  # UI específica del dominio
│       ├── types.ts     # Tipos compartidos para la feature
│       └── *.actions.ts # Server actions (si aplica)
├── shared/
│   ├── components/      # UI genérica (sidebar, data tables, chart wrappers)
│   ├── components/ui/   # Primitivas de Radix + estilos propios
│   ├── constants/       # Catálogos y menús
│   ├── hooks/           # Hooks reutilizables
│   └── lib/             # Utilidades, Supabase clients, formateadores
└── middleware.ts        # Protección de rutas mediante Supabase SSR
```

## Capas principales

### 1. App Router (`src/app`)
- `layout.tsx` define la estructura base (temas, fuentes, `<AppSidebar />`, `<NavUser />`).
- `app/home/dashboard/page.tsx` es un **Server Component** que usa `cache` + `Promise.all` para pedir simultáneamente métricas de dashboard desde `dashboardApi`, `goalsApi`, `financeApi`, `stockEventsApi` y `bankApi`, reduciendo el tiempo al primer render.
- `app/home/transactions` separa responsabilidades: el componente servidor resuelve filtros y catálogos, y delega la interacción a `page.client.tsx`, que maneja búsqueda, formularios y modales.
- `app/api/auth/callback/route.ts` encapsula el callback de Supabase para la autenticación OAuth.
- `app/(auth)/sign-in` alberga la UI pública para iniciar sesión, mientras que `middleware.ts` redirige a esta ruta cuando no existe sesión válida.

### 2. Features (`src/features/<dominio>`)
- Cada módulo opera como **vertical slice** con sus assets. Ejemplo `finance/`:
  - `finance.api.ts` ejecuta consultas Supabase (`createSupabaseServerClient`) filtrando por fecha, categoría, etc.
  - `mapper/` convierte la forma cruda de la tabla `FinanceRecord` en objetos listos para UI (`finance-record.mapper.ts`, `finance-totals.mapper.ts`).
  - `schemas.ts` valida formularios (`FinanceFormValues`, `FilterForm`).
  - `components/` contiene la UI específica (formularios, tablas, filtros).
  - `finance.actions.ts` define server actions (`use server`) que crean/actualizan/eliminan registros y llaman `revalidatePath`.
  - `finance.store.ts` usa Zustand para controlar la visibilidad del modal y los valores iniciales de edición.
- Otros dominios siguen el mismo patrón:
  - `dashboard/` agrega métricas (`cashflow`, `expenses`, `goals-metrics`, `recent-transactions`).
  - `bank/`, `goals/`, `category/`, `stock-events/`, `dollar-price/` encapsulan sus endpoints y conversores.
  - `core/` alberga tipos genéricos (`Option`, `CurrencyType`, `PaymentType`, etc.) usados por múltiples features.

### 3. Shared (`src/shared`)
- **UI**: Primitivas creadas sobre Radix/Tailwind (`components/ui/button`, `dialog`, `sidebar`, `table`, etc.) para mantener un diseño uniforme. Se combinan mediante `class-variance-authority` y `tailwind-merge`.
- **Componentes compuestos**: `AppSidebar`, `NavUser`, `Datatable`, `Logo`, `ThemeProvider`, skeletons y badges.
- **Lib**:
  - `supabase/client.ts` y `supabase/server.ts` crean clientes según el contexto (client-side vs. server-side).
  - `supabase/middleware.ts` contiene la lógica que mantiene las cookies sincronizadas y fuerza la autenticación.
  - `amount.ts`, `utils.ts` y otros helpers para formatear importes, definir tipos y componer clases.
- **Constants**: catálogos (`currency-options`, `payment-type-options`, `record-type-options`) y menú lateral (`shared/constants/menu.tsx`), evitando duplicación en el UI.
- **Hooks**: `use-mobile` detecta breakpoints para adaptar componentes en cliente.

### 4. Middleware de autenticación

- `src/middleware.ts` delega en `shared/lib/supabase/middleware.ts` para refrescar la sesión y sincronizar cookies en cada request.
- Si no existe usuario y la ruta no está en la lista de excepciones (`sign-in`, `api/auth/callback`), se redirige automáticamente al login.
- Este middleware permite que componentes de servidor como `AppSidebar` llamen `supabase.auth.getUser()` sin exponer lógica adicional.

## Flujo típico de datos

1. **Navegación**: el usuario entra a una ruta protegida (`/home/dashboard`). El middleware valida la sesión mediante Supabase SSR.
2. **Server Components**: la página resuelve dependencias con `cache`/`Promise.all` e invoca las APIs de cada feature. Las funciones de `*.api.ts` usan `createSupabaseServerClient` para consultar datos y `mappers` para normalizarlos.
3. **Renderizado**: los componentes compuestos (`DashboardMetrics`, `Cashflow`, etc.) reciben datos ya shapeados; UI genérica vive en `shared/components/ui`.
4. **Interacción cliente**: cuando se requiere estado local (formularios, diálogos, filtros), se pasa el control a un componente cliente que usa `useRouter`, `useTransition`, Zustand y React Hook Form. Ejemplo: `TransactionsPageClient` ejecuta `createFinanceRecordAction` o `updateFinanceRecordAction` y muestra toasts (Sonner).
5. **Mutaciones**: las server actions llaman a la capa `api`, y tras operar con Supabase disparan `revalidatePath` para invalidar el caché de la ruta y mostrar los datos frescos.

## Formularios y validaciones

- Formularios complejos se construyen con la librería UI (`shared/components/ui/form.tsx`), `react-hook-form` y los esquemas de Zod de cada feature.
- La validación se ejecuta tanto en cliente como en servidor (gracias a los schemas compartidos).
- `DatePicker`, `MonthPicker`, `DropdownMenu`, `Select`, etc. provienen de la carpeta `shared/components` y permiten mantener consistencia visual.

## Visualizaciones y tablas

- `shared/components/datatable.tsx` combina TanStack Table con el set de componentes UI para construir listas paginadas, skeletons y paginadores (`datatable-pagination.tsx`).
- Las gráficas (`shared/components/ui/chart.ts`, `features/dashboard/components/*`) se apoyan en Recharts y en wrappers custom para adaptar el estilo.
- Skeletons (`total-card-skeleton`, `datatable-skeleton`) se utilizan con `<Suspense />` para mejorar la percepción de carga.

## Guía para extender la arquitectura

1. **Crear una nueva feature**:
   - Generar carpeta en `src/features/<nombre>` siguiendo la convención de `api` + `schemas` + `mappers` + `components`.
   - Si necesita estado cliente, añadir un store propio en la carpeta de la feature.
2. **Exponer datos en una página**:
   - Resolver fetch en el Server Component usando `cache` o `React.use` para permitir streaming/Suspense.
   - Inyectar componentes cliente únicamente cuando haya interacción que lo requiera.
3. **Consumir Supabase**:
   - Desde server components/actions usar `createSupabaseServerClient`.
   - Desde cliente (si es inevitable) usar `createBrowserSupabaseClient` definido en `shared/lib/supabase/client.ts`.
4. **Compartir UI**:
   - Crear primitivas en `shared/components/ui` en lugar de duplicar estilos.
   - Registrar entradas de navegación en `shared/constants/menu.tsx` para que aparezcan automáticamente en `AppSidebar`.

Con esta estructura se mantiene un flujo claro: **middleware** asegura sesiones, **app** define rutas y compone features, **features** encapsulan dominio y acceso a datos, y **shared** reúne las piezas genéricas. Seguir estas reglas facilita la evolución del producto sin perder consistencia.

