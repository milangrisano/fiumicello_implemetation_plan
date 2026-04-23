# Análisis de Configuración de Landing Page por Rol de Usuario

**Solicitud inicial:** me gustaria que analizaras como esta configurado el landing page de cada rol de usuario

---

La configuración de la **Landing Page** para cada rol de usuario en Fiumicello está orquestada de manera dinámica entre el backend y el frontend. Aquí tienes el análisis detallado de cómo funciona:

### 1. Estructura en el Backend
Cada rol está definido por la entidad `Role` (`backend_fiumicello/src/roles/entities/role.entity.ts`), la cual contiene dos elementos clave para la navegación:
*   **`permissions`**: Un arreglo de strings que define qué acciones puede realizar el usuario.
*   **`defaultRoute`**: Un string que indica a qué ruta debe ser dirigido el usuario inmediatamente después de autenticarse.

### 2. Configuración por Rol (según `seed-data.json`)
Basado en los datos de inicialización del sistema, estas son las páginas de aterrizaje configuradas:

| Rol | Landing Page (`defaultRoute`) | Objetivo Principal |
| :--- | :--- | :--- |
| **Super Admin** | `/utilities` | Acceso total al panel de administración y configuración global. |
| **Admin** | `/utilities` | Gestión administrativa de usuarios, productos y restaurantes. |
| **Manager** | `/sales` | Supervisión de ventas y gestión de mesas (Floor Plan). |
| **Waiter** | `/sales` | Toma de pedidos y visualización del estado de las mesas. |
| **Cashier** | `/sales` | Procesamiento de pagos y cierre de ventas. |
| **Chef** | `/kitchen` | Gestión activa del flujo de cocina (KDS - Kitchen Display System). |
| **Cook** | `/kitchen` | Visualización de pedidos pendientes en cocina. |
| **Guest** | `/guest` | Vista limitada para usuarios nuevos o no autorizados. |

### 3. Lógica de Enrutamiento en el Frontend
El archivo `fiumicello_pos/lib/router/app_router.dart` es el encargado de ejecutar esta redirección mediante `GoRouter`. El flujo lógico es el siguiente:

1.  **Prioridad del `defaultRoute`**: Al hacer login, el sistema verifica si el objeto de usuario devuelto por el backend tiene un `defaultRoute`. Si existe, lo redirige allí automáticamente.
2.  **Mecanismo de Fallback**: Si por alguna razón el `defaultRoute` está vacío, el router utiliza los permisos para decidir:
    *   Permisos de ventas (`sales:manage`, `tables:view`) -> `/sales`.
    *   Permisos de cocina (`kitchen:view`) -> `/kitchen`.
    *   Permisos de administración (`utilities:access`) -> `/utilities`.
3.  **Protección de Rutas**: Aunque un usuario intente entrar manualmente a una URL (ej. un Mesero intentando entrar a `/utilities`), el `app_router` verifica el permiso correspondiente antes de permitir el acceso, redirigiéndolo a su página por defecto si no está autorizado.

### 4. ¿Es una configuración centralizada?
La configuración está **centralizada en la base de datos** del backend (entidad `Role`), pero su ejecución depende de la interacción de varios componentes:
*   **Base de Datos (Single Source of Truth):** Aquí se guarda el `defaultRoute` y los `permissions` de cada rol.
*   **Frontend (Lógica de Navegación):** El archivo `app_router.dart` centraliza la *lógica* de cómo usar esos datos para mover al usuario.

### 5. Modificación desde Interfaz Gráfica (GUI)
Sí, el sistema permite modificar tanto la **Landing Page** como los **Permisos** directamente desde la aplicación sin tocar código:

1.  **Ruta en la App:** Se accede a través de `Utilidades > Roles`.
2.  **Pantalla de Roles (`roles_page.dart`):** Muestra una lista de todos los roles existentes.
3.  **Modal de Accesos (`RolePermissionsModal`):**
    *   Al hacer clic en el botón **"Accesos"** de un rol, se abre un modal.
    *   **Dropdown "Pantalla de Inicio":** Permite seleccionar entre opciones predefinidas como `/utilities`, `/sales`, `/kitchen`, o `/guest`.
    *   **Gestión de Permisos:** Permite activar o desactivar módulos completos mediante checkboxes.
4.  **Restricciones de Seguridad:** 
    *   Solo usuarios con rol **Super Admin** o **Admin** pueden acceder a esta configuración.
    *   El rol **"Super Admin"** tiene sus permisos y ruta de inicio bloqueados por seguridad para evitar dejar el sistema sin administración.

### Archivos clave analizados:
*   **Configuración:** `backend_fiumicello/src/seed/data/seed-data.json`
*   **Lógica de Navegación:** `fiumicello_pos/lib/router/app_router.dart`
*   **Modelo de Datos:** `fiumicello_pos/lib/models/user.dart` y `role.entity.ts`
*   **Interfaz de Usuario:** `fiumicello_pos/lib/page/utilities_page/roles_page.dart` y `role_permissions_modal.dart`