# 🏢 Intranet corporativa — Frontend

Frontend de una intranet para una empresa del sector financiero. Centraliza el acceso de los empleados a sus áreas y permite cargar archivos para procesar reportes (ventas, documentos legales y reportes a centrales de riesgo).

> 🚧 Proyecto en desarrollo: algunos módulos todavía son placeholders.

## ✨ Funcionalidades

- **Autenticación con token (Bearer):** contexto global de React (`AuthContext`), sesión persistente y rutas protegidas y públicas.
- **Dashboard** con accesos por área y layout autenticado (sidebar y navegación).
- **Módulo de reportes** con pestañas:
  - Carga de reportes de **ventas** (CSV).
  - Carga de **documentos legales** (PDF).
  - **Centrales de riesgo (Datacrédito / CIFIN):** carga directa de archivos a **AWS S3** con URLs prefirmadas, inicio del procesamiento en el backend y consulta del estado hasta que termina.
- Componentes de UI reutilizables: inputs, botones, tarjetas de área y mensajes de error.
- Estructura preparada para administración de usuarios y roles, documentos, inventario, cartera y mesa de ayuda.

## 🛠️ Stack

React 19 · Vite · Tailwind CSS · React Router 7 · Axios · Heroicons · React Icons

Consume una API REST en Laravel (repositorio aparte).

## 🗂️ Estructura

```
src/
├── context/      # AuthContext: sesión, token y usuario actual
├── components/
│   ├── Layout/   # AuthenticatedLayout, GuestLayout, Sidebar, Nav, Footer
│   └── UI/       # componentes de formulario reutilizables
└── pages/
    ├── Auth/     # Login, registro
    ├── Dashboard/
    ├── Home/
    └── Reports/  # Ventas, Legal, Centrales (Datacrédito, CIFIN)
```

## 🚀 Cómo ejecutarlo

```bash
git clone https://github.com/balvin22/intranet-frontend.git
cd intranet-frontend
npm install
npm run dev
```

La URL de la API está definida en `src/context/AuthContext.jsx` (por defecto `http://localhost:8001/api`).

## 👤 Autor

**Sebastián Balvín** · [GitHub](https://github.com/balvin22)
