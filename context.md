
# Resumen Exhaustivo del Repositorio: Financial Metrics Dashboard

## 1. Descripción General
Dashboard de métricas financieras con frontend en **React + TypeScript** y backend en **FastAPI**. Permite visualizar, analizar y comparar datos financieros simulados, mostrando KPIs, gráficos y alertas. El proyecto está preparado para desarrollo local y despliegue con Docker.

---

## 2. Estructura del Repositorio

```
├── AGENTS.md                # Guía para agentes y automatización
├── README.md / README.es.md # Instrucciones en inglés y español
├── docker-compose.yml       # Orquestación de servicios
├── backend/                 # Backend FastAPI
│   ├── Dockerfile           # Imagen backend
│   ├── requirements.txt     # Dependencias Python
│   ├── app/
│   │   ├── __init__.py      # Marca el paquete
│   │   ├── main.py          # Inicialización FastAPI
│   │   └── routes.py        # Endpoints, lógica y modelos
│   └── tests/
│       ├── conftest.py      # Configuración tests
│       └── test_routes.py   # Pruebas unitarias API
├── frontend/                # Frontend React + TS
│   ├── Dockerfile           # Imagen frontend
│   ├── package.json         # Dependencias y scripts
│   ├── components.json      # Configuración UI
│   ├── public/
│   │   └── favicon.svg      # Icono
│   ├── src/
│   │   ├── App.tsx          # Componente principal
│   │   ├── main.tsx         # Entry point React
│   │   ├── index.css        # Tailwind y custom CSS
│   │   ├── assets/          # Imágenes (hero.png)
│   │   ├── components/
│   │   │   ├── dashboard/   # Header, KPIs, gráficos
│   │   │   └── ui/          # Card, Skeleton
│   │   └── lib/
│   │       ├── financial-types.ts      # Tipos TS
│   │       ├── financial-utils.ts      # Utilidades métricas
│   │       ├── financial-utils.test.ts # Tests unitarios
│   │       ├── mock-data.ts            # Datos de ejemplo
│   │       └── utils.ts                # Utilidades generales
│   ├── .env.example        # Variables entorno ejemplo
│   ├── tsconfig*.json      # Configuración TypeScript
│   ├── vite.config.ts      # Configuración Vite/proxy
│   └── eslint.config.js    # Linting
└── context.md              # Este resumen
```

---

## 3. Backend (FastAPI)

- **Estructura:**
  - `main.py`: Inicializa la app, CORS, incluye rutas.
  - `routes.py`: Define endpoints REST:
    - `/api/metrics`: Movimientos financieros (mock, filtrables por fecha, categoría, tipo, negocio).
    - `/api/metrics/facets`: Opciones de filtrado y rango de fechas.
    - `/api/metrics/summary`: Resúmenes agrupados (día, semana, mes).
    - `/api/metrics/categories/top`: Top categorías por tipo.
    - `/api/metrics/comparison`: Comparativa entre periodos.
    - `/api/metrics/alerts`: Alertas por anomalías en egresos.
    - `/api/metrics/b2b` y `/api/metrics/b2c`: Movimientos filtrados por tipo de negocio.
  - **Modelos:** Pydantic para validación y tipado estricto.
  - **Datos:** Generación mock, lógica de filtrado, resumen, comparación y alertas.
  - **Tests:**
    - `test_routes.py`: Cobertura de endpoints, filtros, lógica de negocio y alertas.
    - `conftest.py`: Configuración de entorno para tests.
  - **Dependencias:** FastAPI, Uvicorn, Pytest, httpx, debugpy.
  - **Dockerfile:** Imagen ligera, expone puertos 8000 (API) y 5678 (debug).

---

## 4. Frontend (React + TypeScript)

- **Estructura:**
  - `App.tsx`: Orquesta la obtención de datos y renderiza el dashboard.
  - `components/dashboard/`: Header, KPIs, gráficos (Income/Outcome, Profit %).
  - `components/ui/`: Card y Skeleton reutilizables.
  - `lib/financial-types.ts`: Tipos para movimientos, KPIs, datos mensuales.
  - `lib/financial-utils.ts`: Cálculo de KPIs, datos mensuales, formateo.
  - `lib/mock-data.ts`: Datos de ejemplo para pruebas.
  - `lib/financial-utils.test.ts`: Tests unitarios con Vitest.
  - `index.css`: Tailwind + custom properties para temas y gráficos.
  - `vite.config.ts`: Proxy automático `/api` al backend, alias de paths.
  - `package.json`: Scripts (`dev`, `build`, `test`, `lint`), dependencias (React, Vite, Tailwind, Recharts, Vitest, etc).
  - **Dockerfile:** Imagen Node, expone puerto 5173.
  - **.env.example:** Configuración opcional de backend.

---

## 5. DevOps y Configuración

- **docker-compose.yml:**
  - Orquesta ambos servicios, mapea puertos (5173 frontend, 8000 backend), monta volúmenes para hot reload.
  - `depends_on` asegura que el frontend espera al backend.
- **Linting y Formato:** ESLint, configuración moderna para React/TS.
- **TypeScript:** Configuración estricta, paths alias, soporte para Vite y Node.
- **Tailwind CSS:** Custom properties para colores, temas y gráficos.

---

## 6. Testing

- **Backend:**
  - Pytest: tests unitarios y de integración para endpoints, lógica de negocio y alertas.
  - Cobertura de filtros, resúmenes, comparaciones y anomalías.
- **Frontend:**
  - Vitest: tests unitarios para utilidades de métricas y formateo.
  - Mock data para pruebas de componentes.

---

## 7. Flujos de Trabajo y Uso

### Desarrollo Local
1. Clonar el repositorio y situarse en la raíz.
2. Ejecutar:
   ```sh
   docker-compose up --build
   ```
3. Acceder a:
   - Frontend: http://localhost:5173
   - Backend/API: http://localhost:8000
   - Docs API: http://localhost:8000/docs

### Personalización
- Para apuntar a otro backend, copiar `.env.example` a `.env` en frontend y definir `VITE_API_BASE_URL`.
- Los estilos y componentes pueden personalizarse fácilmente gracias a la estructura modular y uso de Tailwind.

---

## 8. Agentes y Automatización

- **AGENTS.md:** Guía para agentes, reglas y skills.
- **Estructura esperada:**
  - `.agents/rules/`: Reglas de trabajo.
  - `.agents/skills/`: Skills reutilizables.
  - `memory-bank/`: Banco de memoria para agentes (si existe).

---

## 9. Dependencias Clave

- **Backend:**
  - fastapi, uvicorn[standard], debugpy, pytest, pytest-cov, httpx
- **Frontend:**
  - react, react-dom, vite, tailwindcss, recharts, vitest, eslint, typescript, lucide-react, clsx, tailwind-merge

---

## 10. Notas y Buenas Prácticas

- El código está fuertemente tipado (Pydantic en backend, TypeScript en frontend).
- El backend genera datos simulados, ideal para pruebas y prototipos.
- El frontend es responsivo, moderno y fácil de extender.
- El testing cubre tanto lógica de negocio como presentación.
- La estructura modular facilita la colaboración y el mantenimiento.

---

Este archivo resume exhaustivamente la arquitectura, archivos, dependencias, flujos y buenas prácticas del repositorio. Es la referencia principal para entender y navegar el proyecto.