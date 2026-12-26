##  Descripción del Proyecto

El frontend de **HelpTask** permite a los usuarios registrarse, iniciar sesión y administrar su flujo de trabajo diario a través de un tablero de control interactivo. Las tareas se organizan dinámicamente en tres estados (*Pendiente*, *En Progreso* y *Completado*), permitiendo la creación, edición y eliminación de tareas en tiempo real.

---

##  Características Principales

- **Landing Page Interactiva (`Welcome`)**: Presentación visual del producto con secciones destacadas y vista previa de interfaz.
- **Módulo de Autenticación (`Login` / `Register`)**:
  - Validación de formularios en el cliente.
  - Persistencia de credenciales simulada mediante `localStorage`.
  - Alternancia para mostrar/ocultar contraseña.
- **Tablero Kanban (`Dashboard`)**:
  - Organización de tareas en 3 columnas por estado.
  - Conteo automático de tareas por categoría.
  - Menú desplegable interactivo en el perfil de usuario con protección de rutas (redirección al Login si no hay sesión activa).
- **Gestión de Tareas (CRUD Local)**:
  - Creación de nuevas tareas mediante modal interactivo.
  - Edición del estado y descripción de tareas existentes.
  - Eliminación instantánea de elementos del estado.
- **Diseño UI/UX Dark Theme**: Paleta oscura con contrastes vibrantes, animación de carga y bordes decorativos con CSS puro.

---

##  Tecnologías Utilizadas

- **Core**: [React 18](https://reactjs.org/) (JavaScript ES6+)
- **Enrutamiento**: [React Router DOM v6](https://reactrouter.com/)
- **Estilos**: CSS3 Puro (Variables CSS, CSS Grid, Flexbox, Keyframe Animations)
- **Tipografías**: Google Fonts (*Syne* y *DM Sans*)
- **Persistencia Temporal**: Web Storage API (`localStorage`)

---

##  Estructura del Proyecto

```text
helptask-front/
├── src/
│   ├── assets/              # Recursos gráficos (imágenes, logos e íconos)
│   │   ├── dev.png
│   │   ├── Web.png
│   │   ├── kanban.png
│   │   ├── auth.png
│   │   ├── rapido.png
│   │   └── espacio.png
│   ├── components/          # Componentes globales y vistas de autenticación
│   │   ├── Footer.js        # Pie de página institucional
│   │   ├── Footer.css
│   │   ├── Login.js         # Vista de Inicio de Sesión
│   │   ├── Login.css        # Estilos compartidos de autenticación
│   │   ├── Register.js      # Vista de Registro de usuario
│   │   ├── Register.css
│   │   ├── Welcome.js       # Página principal / Landing page
│   │   └── Welcome.css
│   ├── pages/               # Vistas principales del sistema
│   │   └── Dashboard/
│   │       ├── Dashboard.js # Tablero principal de tareas (Kanban)
│   │       ├── Dashboard.css
│   │       ├── TaskCard.js  # Tarjeta individual de tarea
│   │       ├── TaskCard.css
│   │       ├── TaskModal.js # Modal para crear/editar tareas
│   │       └── TaskModal.css
│   ├── App.js               # Definición de rutas principales
│   ├── App.css              # Estilos globales y reseteo base
│   └── index.js             # Punto de entrada de la aplicación React
└── package.json             # Dependencias y scripts del proyecto
