# Integración del POS Backend: Mapa de Mesas y Logística Integral de Pedidos

Este plan define cómo transformaremos el actual 'Borrador de Caja' local en un Sistema de Punto de Venta conectado e inteligente. Resolveremos tres retos operativos a la vez:
1. Locales con mesas físicas (Floor Plan iterativo).
2. Tramos de modo feria o barras de comida rápida ("Comedor libre").
3. Canalización de "Pedidos para Llevar" y "Domicilios" (WhatsApp/App Fiumicello).

## User Review Required

> [!CAUTION]  
> Para poder ubicar de manera gráfica a las mesas para evocar el espacio real, añadiré dos columnas a la Base de datos: `x` e `y`. Estrictamente servirán como píxeles referenciales de la posición visual de cada mesa respecto al plano visual, sin alterar la verdadera cardinalidad de las mesas (que seguirá siendo su ID/Nombre). 
> 
> **Artefacto de Enrutamiento de Ventas**: Voy a añadir un nuevo enum o tipo de orden (`orderType`) con los valores: `DINE_IN` (Comedor), `TAKEAWAY` (Para Llevar), y `DELIVERY` (Domicilio). ¿Estás de acuerdo con añadir los botones centrales de bifurcación, descritos en el punto 3, en la página inicial del POS para guiar al Mesero ágilmente?

## Proposed Changes

---
### 1. Backend API y Base de Datos (NestJS)

#### [MODIFY] `src/tables/entities/table.entity.ts`, `dto/create-table.dto.ts`
- Agregar `x` e `y` numéricos. (Puramente lógicos/visuales para evocar al espacio).

#### [NEW] `src/sales/order-type.enum.ts`
- Enum `OrderType` (`DINE_IN`, `TAKEAWAY`, `DELIVERY`).

#### [MODIFY] `src/sales/entities/sale.entity.ts`, `dto/create-sale.dto.ts`
- Modificar el DTO permitiendo: `tableId` (opcional), `dinerName` (opcional), `orderType` (requerido).

#### [MODIFY] `src/sales/sales.service.ts`
- Permitir la inyección de la venta saltando la validación estricta de una Mesa Ocupada si el `orderType` es `TAKEAWAY` o `DELIVERY`, y simplemente apilar los pedidos en curso nominalmente.

---
### 2. Constructor de Mesas (Área de Utilidades del POS)

#### [NEW] `lib/models/table.dart` & `lib/services/table_service.dart`

#### [NEW] `lib/page/utilities_page/table_builder_page.dart`
- Interfaz gráfica fluida usando un `Stack` interactivo con `Draggable`s. Un panel donde soltar rectángulos (Mesas) en el plano arrastrándolos según el capricho del local y enviando la respectiva petición de coordenadas XY al sistema.

---
### 3. Bifurcación General y "Floor Selection" (Caja POS)

Para resolver la omnicanalidad (Comedor vs Llevar vs Domicilio), alteraremos el punto de de choque principal cuando un mesero da click en "Crear Venta". 

#### [NEW] `lib/page/sales_pages/order_type_selection.dart` (o Modificación a un Panel Lateral de Ventas)
- Antes de arrojar productos ciegamente o elegir mesas, se mostrarán las opciones pilares (Bandeja Rápida de Acción):
  - 🍽️ **Comedor**: 
    - Verificaremos si el Restaurante posee Mesas. Si sí: Abre el plano visual. Si das clic a una, aterriza en Caja con esa mesa asignada en modo `DINE_IN`.
    - Si no posee Mesas (Modo feria): Aterriza en la Caja directamente y se pide el Nombre para el autoincremental `DINE_IN`.
  - 📦 **Para Llevar**: 
    - Va directo a Caja ignorando plano de mesas. Modo `TAKEAWAY`. Se exige Nombre.
  - 🏍️ **Domicilio**: 
    - Va directo a Caja. Modo `DELIVERY`. Exige Nombre y abre la posibilidad técnica a guardar Referencia (Ej: el Repartidor/AppOrigen).

#### [MODIFY] `lib/page/sales_pages/sales_page.dart`
- Implementar el envío formal HTTP.
- Ciclo: `createSale` -> `addItems` -> `updateStatus a COMMANDED`.

---
### 4. Flujo Dinámico en Kitchen Display Page

#### [MODIFY] `lib/page/utilities_page/kitchen_display_page.dart`
- Leer el nuevo `orderType`. Reaccionar enriqueciendo UI: 
  - Si es **DELIVERY**, pintar un pin de "Moto/Delivery" al chef para que se empaque al vacío en lugar de en platería, por ejemplo.
  - El sistema de Titulación cambiará a: *"Mesa 4"* (Si existe) vs *"Ana #24 - Para Llevar"* vs *"Delivery #12 - WSP"*.

## Verification Plan
1. Alteraré las bases de datos de NestJS (Tabla Tables y Sales).
2. Desarrollaré el Floor Builder, posicionando la Mesa 1 y Mesa 2 en un layout.
3. Ingresaré el POS. Daré click a 🍽️ **Comedor**, seleccionaré la *Mesa 2* e inyectaré una Pizza.
4. Repetiré proceso dando Click a 🏍️ **Domicilio**. Se exigirá "Nombre" = "PedidosYa - Luis".
5. Verificaremos que Cocina recibe ambos WebSockets en tiempo real distinguiendo visualmente las modalidades de la orden.
