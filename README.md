# Plataforma ERP / POS Multi-Tienda con Facturación Electrónica (SRI)

![Estado](https://img.shields.io/badge/Estado-En%20Operaci%C3%B3n-0D9488?style=flat-square)
![Periodo](https://img.shields.io/badge/Periodo-2026-1E3A5F?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-.NET%208%20%7C%20Clean%20Architecture%20%7C%20CQRS%20%7C%20SQL%20Server-512BD4?style=flat-square)
![Frontend](https://img.shields.io/badge/Frontend-Angular%2019.2%20%7C%20TypeScript%205.7%20%7C%20PrimeNG%2019-0284C7?style=flat-square)

> **Nota sobre propiedad intelectual y seguridad:** Este repositorio documenta la arquitectura técnica (*Case Study*) y la evidencia visual de una plataforma empresarial multi-tenant. Por confidencialidad y protección de propiedad intelectual, el código fuente (backend y frontend), las configuraciones, los certificados digitales de firma electrónica y los datos comerciales se mantienen en repositorios e infraestructura privada.

---

## 1. Resumen Ejecutivo

Plataforma web **ERP / POS multi-tienda y multi-sucursal** orientada a comercios minoristas, mayoristas y talleres de servicio técnico. Centraliza la operación comercial, financiera, tributaria y administrativa en una arquitectura desacoplada con aislamiento de datos por tienda (*tenant*), facturación electrónica conforme a los esquemas oficiales de Ecuador (**SRI**) y despliegue automatizado hacia producción.

* **Periodo:** 2026 (confirmar mes/año exactos si aplica en la entrega).
* **Problema resuelto:** Unificar ventas de mostrador, control de inventario/kardex por sucursal, cuentas por cobrar y pagar, turnos de caja, tickets de reparación y emisión de comprobantes electrónicos en un solo sistema trazable, evitando descuadres de stock, duplicidad de documentos fiscales y reprocesos contables.
* **Alcance técnico:** API REST en **.NET 8** bajo **Clean Architecture + CQRS (`MediatR`)**, persistencia multi-tenant en **SQL Server** con **EF Core 9**, firma digital **XAdES-BES** y generación de RIDE en PDF, aplicación web empresarial en **Angular 19.2 + PrimeNG 19**, tareas automáticas en segundo plano y pipeline **CI/CD con GitHub Actions** hacia VPS Linux (`systemd`).

---

## 2. Arquitectura del Sistema

```mermaid
flowchart LR
    subgraph WEB["Frontend Web (Angular 19.2 / TypeScript 5.7)"]
        UI["Shell Administrativo + Menú Dinámico<br/>(PrimeNG 19 + Chart.js 4.5)"]
        POS["POS, Inventario, Compras,<br/>Caja, CxC/CxP y Tickets"]
        SEC_FE["Guards + Interceptores HTTP<br/>(JWT, 401, Loader, Errores)"]
        UI <--> POS
        POS <--> SEC_FE
    end

    subgraph API["Backend ASP.NET Core 8 (Clean Architecture + CQRS)"]
        REST["API Controllers + Middleware Global<br/>(Swagger / OpenAPI, GZIP, CORS)"]
        APP["Application Layer<br/>(Commands / Queries / Handlers · MediatR 13<br/>FluentValidation 12 · AutoMapper 12)"]
        DOM["Domain Layer<br/>(Entidades, Enums y Contratos)"]
        INFRA["Infrastructure Layer<br/>(EF Core 9, Tenant Resolver, Caché,<br/>XAdES-BES, QuestPDF, ClosedXML, MailKit)"]
        BG["Hosted Services<br/>(Cola SMTP, CxC vencidas, Gastos recurrentes)"]
        REST --> APP --> DOM
        APP --> INFRA
        BG --> INFRA
    end

    subgraph DATA["SQL Server (Aislamiento Multi-Tenant)"]
        CENTRAL[("Catálogo Central<br/>(Mapeo de Tenants y Acceso)")]
        TENANT[("Bases de Datos por Tienda<br/>(Operación, Stock, Finanzas y Fiscal)")]
    end

    subgraph EXT["Servicios Externos"]
        SRI["Servicios Web Tributarios<br/>(Recepción y Autorización XML · TLS 1.2)"]
        SMTP["Servidores SMTP<br/>(Configurables por Tienda)"]
    end

    SEC_FE <-->|"HTTPS / REST + JWT<br/>(JSON y Blobs PDF/Excel)"| REST
    INFRA <--> CENTRAL
    INFRA <--> TENANT
    INFRA <-->|"SOAP / HTTPS (XSD + XAdES-BES)"| SRI
    BG -->|"Envío asíncrono + adjuntos"| SMTP
```

### Separación por Capas
* **Backend (`Domain` · `Application` · `Infrastructure` · `API`):** Los controladores envían *Commands* y *Queries* a través de `MediatR`; un *pipeline behavior* ejecuta `FluentValidation` antes de cada *handler* y `AutoMapper` proyecta hacia DTOs. Un middleware global estandariza las respuestas JSON (estado, mensaje, código de negocio y datos) diferenciando errores de validación, reglas de negocio y excepciones inesperadas.
* **Frontend (Arquitectura híbrida modular + *standalone*):** Organizado por dominios (`core`, `shared`, `auth`, `modules`, `services`, `models` y `features`) con carga diferida (`loadChildren` / `loadComponent`), shell administrativo impulsado por menús dinámicos desde el backend y gestión de estado reactivo con `RxJS` (`BehaviorSubject` / `Subject`) y formularios reactivos.

---

## 3. Dominios y Módulos de Negocio

| Área | Capacidades Implementadas |
| :--- | :--- |
| **Seguridad y Multi-Tienda** | Empleados, autenticación, roles dinámicos, permisos granulares, menús asignables, empresas, sucursales, dispositivos, branding corporativo y aislamiento de bases de datos por tienda. |
| **Ventas y Punto de Venta (POS)** | Búsqueda reactiva de productos/clientes, categorías, promociones, cálculo remoto de totales/descuentos/impuestos, medios de pago múltiples (efectivo, tarjeta, transferencia, cheque y crédito) y comprobantes con adjuntos. |
| **Catálogo e Inventario** | Productos, marcas, modelos, categorías, precios, impuestos, proveedores, existencias por sucursal, ajustes, alertas de stock, kardex, transferencias entre sucursales y cargas masivas desde Excel. |
| **Compras y Finanzas** | Compras directas e importación de XML de proveedores, cuentas por pagar, cuentas por cobrar con antigüedad de saldos y pagos distribuidos, bancos/movimientos, gastos, centros de costo y presupuestos proyectados. |
| **Caja y Conciliación** | Aperturas, cierres, arqueos, movimientos por origen, autorizaciones, cuentas puente, control de concurrencia sobre el turno y conciliación con formas de pago y bancos. |
| **Facturación Electrónica (SRI)** | Facturas, notas de crédito, notas de débito, guías de remisión, comprobantes locales, secuenciales, consulta de estados de recepción/autorización, historial XML/PDF y descarga de RIDE. |
| **Servicios Técnicos** | Tickets de reparación, asignación de técnico y prioridad, presupuestos, seguimiento de estados, adjuntos de evidencia y facturación directa desde el ticket. |
| **Reportes, Dashboard y Correo** | Indicadores en tiempo real (ventas, tickets, inventario, caja), libro de ventas, flujo de caja y utilidad, exportaciones Excel/PDF y campañas de correo masivo con SMTP personalizable por tienda. |

---

## 4. Stack Tecnológico

### Backend e Infraestructura
| Capa | Tecnologías y Versiones |
| :--- | :--- |
| **Plataforma y API** | `.NET 8` · `ASP.NET Core Web API` · C# (*nullable enabled*) · `Swashbuckle 6.6.2` (Swagger/OpenAPI con Bearer) |
| **Arquitectura y Patrones** | `MediatR 13.0.0` (CQRS) · `FluentValidation 12.0.0` · `AutoMapper 12.0.1` |
| **Datos y Multi-Tenancy** | `Entity Framework Core 9.0.5` · **SQL Server** · Migraciones y resolución dinámica de cadena de conexión por *tenant* con caché en memoria |
| **Documentos, Firma y Correo** | `FirmaXadesNetCore 1.1.0` (XAdES-BES) · `QuestPDF 2025.7.1` (RIDE/PDF) · `ClosedXML 0.105.0` (Excel) · `QRCoder 1.6.0` · `NETCore.MailKit 2.1.0` |
| **Seguridad y Rendimiento** | `JWT Bearer 8.0.18` · Cifrado **AES-GCM** para secretos fiscales · `HttpClientFactory` (TLS 1.2) · Compresión GZIP · `Response Caching` · `BenchmarkDotNet 0.13.6 / 0.15.2` |
| **CI/CD y Despliegue** | **GitHub Actions** · Publicación `.NET 8` · Despliegue remoto por **SSH/SCP** a VPS Linux · Gestión de servicio con **`systemd`** |

### Frontend Web
| Capa | Tecnologías y Versiones |
| :--- | :--- |
| **Core y UI** | `Angular 19.2` (CLI `19.2.15`, Application Builder AOT) · `TypeScript 5.7` · `PrimeNG 19.1.4` (`PrimeLara / PrimeUIX Themes 1.2.5`) · `PrimeIcons 6.0.1` · `SCSS` responsivo |
| **Visualización y UX** | `Chart.js 4.5.1` (integrado con PrimeNG Chart) · `ngx-toastr 19.0.0` (integrado a PrimeNG) · `RxJS 7.8` · `Zone.js 0.15` · `Angular Animations` |
| **Calidad y Diagnóstico** | `Jasmine 5.6` · `Karma 6.4` · `Webpack Bundle Analyzer 4.7` |

---

## 5. Flujos Operativos Clave

1. **Venta y POS transaccional:** El frontend ejecuta búsquedas reactivas cancelables, valida stock disponible y calcula totales/impuestos contra el backend. Al confirmar la venta, un *handler* ejecuta en una sola **transacción de EF Core** la inserción de la venta/detalles, el descuento de inventario/kardex, el movimiento de caja o banco y la cuenta por cobrar si corresponde crédito.
2. **Emisión de Facturación Electrónica (SRI):** Obtiene la configuración fiscal de la tienda (con claves protegidas por AES-GCM), construye el XML oficial, lo **valida contra esquemas XSD**, aplica la **firma digital XAdES-BES**, transmite al servicio de recepción en TLS 1.2, consulta la autorización, archiva XML autorizado y genera el **RIDE en PDF** con identidad visual y QR para descarga/impresión y despacho por correo.
3. **Compras, Cuentas y Transferencias:** Permite registrar compras (manual o importando XML), alimentar stock y generar cuentas por pagar; distribuir pagos entre múltiples documentos pendientes actualizando saldos y movimientos bancarios; y ejecutar transferencias de inventario entre sucursales (salida origen → recepción destino).
4. **Turnos de Caja y Servicios Técnicos:** Controla apertura/cierre de caja protegido contra colisiones mediante concurrencia optimista (`rowversion`), y gestiona el ciclo completo de reparación (recepción → diagnóstico/presupuesto → adjuntos → facturación).
5. **Automatización en Segundo Plano:** *Hosted services* con *scopes* independientes atienden la cola de correos masivos por tienda, actualizan diariamente las cuentas por cobrar vencidas y proyectan gastos recurrentes.

---

## 6. Evidencia Visual

| Inicio de sesión y branding por tienda | Panel principal y módulos dinámicos |
| :---: | :---: |
| ![Inicio de sesión](./media/1.png) | ![Panel principal de módulos](./media/2.png) |
| **Gestión de clientes y carga masiva** | **Listado de ventas y estados** |
| ![Gestión de clientes](./media/3.png) | ![Listado de ventas](./media/4.png) |
| **Registro de nueva venta (POS)** | **Kardex y movimientos de inventario** |
| ![Registro de nueva venta POS](./media/5.png) | ![Kardex y movimientos de inventario](./media/6.png) |

---

## 7. Seguridad, Confiabilidad e Integridad de Datos

* **Autenticación y autorización granular:** JWT con emisor, audiencia, expiración y claims de tienda/sucursal/rol/permisos; bloqueo automático tras intentos fallidos; guards de ruta e interceptores HTTP que cierran sesión automáticamente ante expiración o respuestas `401`.
* **Consistencia financiera e inventario:** Transacciones coordinadas en EF Core (con aislamiento serializable disponible en operaciones críticas), `rowversion` en turnos de caja, validación de períodos cerrados de inventario, protección de secuenciales, prevención de duplicidad de documentos fiscales y trazabilidad de usuarios/fechas.
* **Protección de configuración y operación:** Secretos externos en el pipeline de despliegue y variables de entorno, cifrado **AES-GCM** para credenciales sensibles de facturación, comunicación tributaria restringida a **TLS 1.2**, soporte de `ForwardedHeaders` detrás de proxy inverso, límites de tamaño para archivos/solicitudes y control de estados de carga/bloqueo anti-doble envío en el frontend.