# Planificación de Control de Accesos y Permisos (Fiumicello)

Para dejar de "dar vueltas en círculos" con los permisos, es fundamental entender que la seguridad de una aplicación moderna se divide en **dos capas obligatorias**: La capa visual (Frontend/Flutter) y la capa de datos (Backend/NestJS).

Si solo ocultamos botones o redirigimos pantallas en Flutter, un usuario malintencionado podría consultar la API directamente. Si solo aseguramos la API, el usuario verá botones que no funcionan y pantallas vacías, lo cual es una mala experiencia.

## 1. Explicación del Modelo de Doble Capa

### Capa 1: Frontend (Flutter / App UI)
El objetivo del Frontend es **guiar al usuario** y **ocultar lo que no necesita ver**.
*   **Enrutamiento (`app_router.dart`):** Si un rol no tiene un permiso (ej. `kitchen:view`), el sistema ni siquiera le permite navegar a esa URL (`/kitchen`). Si lo intenta, lo redirige a su área permitida.
*   **Visibilidad de UI (`role_permissions_modal.dart` y vistas):** Si un usuario puede ver la cocina (`kitchen:view`) pero no interactuar (`kitchen:edit`), el Frontend oculta el botón de "Marcar como Listo".

### Capa 2: Backend (NestJS / API)
El objetivo del Backend es **la verdadera seguridad**. Es el muro final.
*   Aunque el Frontend se equivoque y muestre la pantalla de "Usuarios", cuando la app intente hacer un `GET /api/users`, el Backend revisa el Token (JWT).
*   Si el Token dice que eres un "Cocinero", el Backend rechaza la petición con un `403 Forbidden`. La pantalla en Flutter se quedará cargando o mostrará un error ("No tienes acceso"), pero **los datos reales nunca salen del servidor**.

---

## 2. Mapa de Permisos Definidos (Source of Truth)

Basado en el archivo `role_permissions_modal.dart`, este es el estándar que debemos respetar en ambas capas:

| Permiso (Key) | ¿Qué hace en el Frontend (Flutter)? | ¿Qué debe bloquear en el Backend (NestJS)? |
| :--- | :--- | :--- |
| `utilities:access` | Permite entrar a `/utilities`. | Comodín visual, no bloquea APIs específicas por sí solo. |
| `utilities:roles` | Muestra el botón de Roles y entra a `/roles`. | `GET, POST, PUT, DELETE /api/roles` |
| `utilities:users` | Muestra el botón de Usuarios y entra a `/users`. | `GET, POST, PUT, DELETE /api/users` |
| `utilities:products` | Entra a `/products`. | `POST, PUT, DELETE /api/products` |
| `utilities:categories` | Entra a `/categories`. | `POST, PUT, DELETE /api/categories` |
| `utilities:payment_methods` | Entra a `/payment-methods`. | `POST, PUT, DELETE /api/payment-methods` |
| `utilities:restaurants` | Entra a `/restaurants`. | `POST, PUT, DELETE /api/restaurants` |
| `utilities:terminals` | Entra a `/terminals`. | `POST, PUT, DELETE /api/terminals` |
| `tables:view` | Permite ver el Floor Plan (mapa visual). | `GET /api/tables` |
| `tables:manage` | Permite acceder a la configuración de mesas. | `POST, PUT, DELETE /api/tables` |
| `sales:manage` | Permite crear pedidos nuevos en una mesa/takeaway. | `POST /api/sales` |
| `sales:manage_active_payments`| Permite ver pedidos activos y cerrarlos (pagarlos). | `PATCH /api/sales/:id/pay` |
| `sales:view_history` | Entra a `/sales-history` y `/global-stats`. | `GET /api/sales/history` o endpoints de estadísticas. |
| `kitchen:view` | Entra a `/kitchen` y visualiza comandas activas. | `GET /api/sales/active` (Ventas en progreso). |
| `kitchen:edit` | Habilita botón "Preparar" y "Listo". | `PATCH /api/sales/:id/status` (Cambio de estado en cocina). |

nota: Es importante señalar que los roles, Super Admin y Admin tienen permisos para entrar a todas las vistas anteriormente definidas, esto tambien debe configurarse en los api.
 
 ---

## 3. Plan de Acción (Paso a Paso) para Solucionar Definitivamente

### Fase 1: Blindaje del Backend (NestJS)
1.  **Crear el Decorador de Permisos:** Crear un decorador personalizado en NestJS (ej. `@RequirePermissions('utilities:users')`).
2.  **Crear el Guard de Permisos (`PermissionsGuard`):** Un guard que lea el decorador, extraiga los permisos del JWT del usuario actual, y valide si el usuario tiene la llave requerida.
3.  **Aplicar el Guard en los Controladores:** Ir controlador por controlador y colocarle el decorador correspondiente encima de las rutas sensibles.
4.  **Actualizar el Modelo de Rol:** Asegurar que la entidad `Role` en la base de datos pueda almacenar la "Pantalla de Inicio" (`landing_page` o `default_route`) asignada a cada rol para guardar a dónde deben ser redirigidos.

### Fase 2: Consolidación del Frontend (Flutter)
1.  **Centralización de Lógica de Permisos (Arquitectura):** Concentrar toda la lógica de validación en un único punto (ej. un `PermissionService` o extensiones sobre el modelo `User`). Evitar lógica duplicada en los widgets; en su lugar, usar un estándar como `if (user.canAccess(AppPermissions.utilitiesUsers))`.
2.  **Gestión Dinámica de Roles y Pantalla de Inicio (`roles_page.dart`):** Implementar la interfaz gráfica para que el Administrador seleccione qué permisos específicos tiene cada Rol **y defina cuál será la "Pantalla de Inicio" (Landing Page) por defecto (ej. `/kitchen` para un Chef, `/sales` para un Mesero/Cajero).**
3.  **Revisión del Router (`app_router.dart`):** Simplificar el router delegando la validación al servicio centralizado. Además, **configurar la redirección post-login** para que el usuario aterrice automáticamente en la "Pantalla de Inicio" que su rol tiene configurada.
4.  **Ocultamiento de Menús (`utilities_page.dart`):** Utilizar un widget envolvente o una función centralizada para garantizar que si un rol no tiene un permiso activado, el botón correspondiente directamente no aparezca.
5.  **Manejo de Errores de API:** Configurar interceptores para que si el Backend devuelve un `403 Forbidden`, Flutter muestre un Snackbar informativo.
