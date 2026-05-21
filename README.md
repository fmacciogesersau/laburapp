# 🚀 LaburApp - Portal de Registro y Semáforo de Compañeros

**LaburApp** es un portal web de control horario y presencia de equipo diseñado con una estética ultra-moderna de tipo **Dark Glassmorphism** (tarjetas translúcidas con desenfoque de fondo, degradados vibrantes y micro-animaciones dinámicas).

Esta aplicación ha sido estructurada como una **Single Page Application (SPA) nativa en Vanilla ES6 Modules**, cargando Supabase mediante CDN. Al no tener dependencias de compilación ni requerir Node.js/npm, ofrece un rendimiento inmediato (0ms de tiempo de build), carga instantánea y máxima simplicidad para ser alojada de forma **100% gratuita en GitHub Pages**.

---

## 🛠️ Características Principales

1. **Autenticación Completa**: Registro y login de usuarios con control de perfiles seguros mediante Supabase Auth.
2. **Perfiles Enriquecidos**: Cada compañero cuenta con foto de perfil (avatar), nombres, descripción y fecha de cumpleaños.
3. **Control Horario Inteligente (Fichajes)**:
   - Registro rápido de "Ingreso" y "Egreso".
   - Soporte automático para hora y fecha actual por defecto.
   - Selector manual de fecha/hora si se olvida fichar a tiempo (con validación de cruce de horas).
   - Contador dinámico de horas trabajadas y dial circular SVG de progreso diario (basado en jornada de 8 hs).
4. **Historial Mensual Interactivo**:
   - Vista de calendario completo hecho a medida (sin librerías pesadas).
   - Marcadores de estado diarios (verde con check para jornadas completas, amarillo para turnos activos).
   - Modal interactivo detallado al hacer clic en cualquier día, mostrando el desglose turno por turno con duración parcial y total del día.
5. **Semáforo de Presencia (Compañeros)**:
   - Panel en tiempo real que muestra quién está disponible hoy (🟢 Conectado) y quién no (⚫ Fuera de turno / Inactivo).
   - Buscador textual instantáneo por nombre o rol.
   - Filtro de disponibilidad interactivo.
   - **Módulo de Celebración**: ¡Banners festivos interactivos para los compañeros que cumplen años hoy! 🎂🎈
6. **Seguridad y Portabilidad**:
   - Soporte híbrido para credenciales de Supabase: se pueden usar variables de entorno locales o ingresarlas de forma interactiva en la app y guardarlas localmente en el navegador (`localStorage`) evitando exponer claves públicas en el repositorio de GitHub.

---

## 📁 Estructura de Archivos

```text
laburapp/
├── index.html            # Estructura base HTML5 semántica y carga de CDNs
├── index.css             # Hojas de estilo globales, variables HSL, Glassmorphism y Responsive
├── README.md             # Este manual de usuario y documentación técnica
├── supabase_schema.sql   # Script de base de datos listo para copiar y pegar en Supabase
└── js/
    ├── app.js            # Orquestador del estado de la SPA y router de pestañas
    ├── supabaseClient.js # Adaptador y cliente de conexión con Supabase
    ├── setup.js          # Componente de configuración de credenciales iniciales
    ├── auth.js           # Componente de Login, Registro y subida de avatares
    ├── tracker.js        # Módulo de fichaje en tiempo real con contador y selector manual
    ├── history.js        # Módulo de calendario de historial con modal de desglose
    └── colleagues.js     # Semáforo de presencia en tiempo real y buscador
```

---

## 🚀 Guía de Configuración Rápida

### Paso 1: Configurar la Base de Datos en Supabase
1. Crea un proyecto gratuito en [Supabase](https://supabase.com/).
2. En la barra lateral izquierda de tu proyecto Supabase, entra al **SQL Editor**.
3. Haz clic en **New query** (Nueva consulta), pega el contenido completo del archivo [`supabase_schema.sql`](file:///C:/Users/fmaccio/.gemini/antigravity/scratch/laburapp/supabase_schema.sql) y presiona el botón **Run** (Ejecutar).
   *Esto creará automáticamente las tablas `profiles` y `work_logs` junto con las políticas de Row Level Security (RLS) y un trigger para autocompletar perfiles durante los registros.*

### Paso 2: Crear el Bucket de Almacenamiento para las Fotos de Perfil
Para permitir que los usuarios suban sus fotos de perfil:
1. En tu panel de Supabase, ve a la sección **Storage** (Almacenamiento).
2. Haz clic en **New bucket** (Nuevo bucket).
3. Nómbralo exactamente **`avatars`**.
4. **IMPORTANTE**: Activa la casilla de **Public bucket** (esto permite que las fotos de perfil se puedan visualizar públicamente mediante URLs).
5. Guarda el bucket. *(Opcional: Si quieres configurar la seguridad, puedes añadir una política de subida que permita insertar archivos a los usuarios autenticados).*

---

## 💻 Cómo Ejecutar en Local

¡No necesitas instalar nada! Al ser código nativo ES Modules:

### Opción A: Abrir directamente (Local Server recomendado)
Debido a políticas de seguridad del navegador para módulos JavaScript (`CORS` con `file://`), se recomienda abrir los archivos usando un servidor web local simple en lugar de hacer doble clic directo en el archivo `index.html`.
*   **Si usas VS Code**: Haz clic derecho en `index.html` y selecciona **Open with Live Server** (requiere la extensión Live Server).
*   **Si tienes Python**: Abre una consola en la carpeta `laburapp` y ejecuta:
    ```bash
    python -m http.server 8000
    ```
    Luego ingresa a `http://localhost:8000` en tu navegador.
*   **Si tienes PHP**: Ejecuta en la terminal:
    ```bash
    php -S localhost:8000
    ```

### Configuración en el primer inicio:
Al ingresar por primera vez, verás la pantalla de **Configuración Inicial**. Copia la **URL de tu Proyecto** y la **Anon Key** (disponibles en *Settings > API* en Supabase) y conéctate. Las credenciales se guardarán localmente de forma segura en tu navegador.

---

## 🐙 Despliegue en GitHub Pages (100% Gratis)

Alojar LaburApp en GitHub es sumamente sencillo porque solo requiere subir archivos estáticos:

1. Crea un nuevo repositorio público en tu cuenta de GitHub (ej. `laburapp`).
2. Sube todo el contenido de la carpeta `laburapp` al repositorio (puedes usar Git o la interfaz web de GitHub).
3. En tu repositorio de GitHub, ve a **Settings** (Configuración) &gt; **Pages** (en la barra lateral).
4. En la sección **Build and deployment**, bajo *Source*, selecciona **Deploy from a branch**.
5. Bajo *Branch*, elige la rama principal (`main` o `master`) y la carpeta raíz (`/root`), luego haz clic en **Save** (Guardar).
6. ¡Listo! En un par de minutos, GitHub te dará un enlace público con tu portal funcional (ej. `https://tu-usuario.github.io/laburapp/`).

*Cualquier compañero podrá ingresar a ese enlace, registrarse con su correo, configurar su perfil y comenzar a fichar. Toda la información se sincronizará automáticamente en tiempo real en la base de datos de Supabase.*
