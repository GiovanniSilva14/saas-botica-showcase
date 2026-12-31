# SaaS para boticas del Perú

Sistema web multi-tenant para boticas: punto de venta, inventario por lotes y vencimientos, compras, medicamentos controlados, reportes y boleta electrónica.

`Python 3.13` · `Django 5.2` · `Django Ninja` · `HTMX` · `Tailwind CSS` · `PostgreSQL 17` · `Redis + Huey` · `Docker`

> **Estado:** en desarrollo, con las funciones principales terminadas. Aún no emite boletas reales ni acredita uso por clientes.
> **Código privado.** Este repositorio muestra el diseño, las decisiones y los resultados.

**Contenido:** [Problema](#el-problema) · [Funciones](#funciones) · [Capturas](#capturas) · [Arquitectura](#arquitectura) · [Datos](#modelo-de-datos) · [Decisiones](#tres-decisiones-técnicas) · [Calidad](#calidad) · [Qué haría distinto](#qué-haría-distinto) · [Mi rol](#mi-rol)

## El problema

Una botica no controla solo cantidades. El mismo producto llega en lotes con vencimientos distintos, se compra por caja y se vende por unidad, y algunos medicamentos exigen receta y un libro de control.

Con un inventario que guarda un único número por producto cuesta responder:

- ¿Qué lote debo vender primero y cuáles están por vencer?
- ¿Por qué el stock no coincide con lo que hay en el estante?
- ¿Cuánto gané este mes?
- ¿Cuadra el libro de medicamentos controlados?

El sistema registra cada entrada y salida por lote, y de ahí obtiene el stock, los costos, los avisos y los reportes.

## Funciones

✅ Implementado · 🟡 Parcial · ⬜ Pendiente

| Función | Estado | Detalle |
|---|:-:|---|
| Varias boticas en un solo sistema | ✅ | Datos separados; alta, suspensión y baja con entrega de una copia |
| Punto de venta | ✅ | Teclado y lector de barras, varios medios de pago, turnos de caja y tickets |
| Inventario por lotes | ✅ | Sale primero lo que vence antes; historial de movimientos que no se edita |
| Conteo físico | ✅ | Hoja de Excel, reporte de diferencias y aprobación |
| Compras | ✅ | Órdenes, recepción, cuentas por pagar y devoluciones |
| Medicamentos controlados | ✅ | Recetas, libro de control, balances y autorización del químico |
| Reportes | ✅ | Diario y mensual, con gráficos y exportación a Excel |
| Roles y permisos | 🟡 | Administrador, químico y vendedor; el rol de almacén aún no se asigna desde la interfaz |
| Varias sedes por botica | 🟡 | El modelo de datos las admite; falta completar la interfaz |
| Boleta electrónica (SUNAT) | 🟡 | XML firmado, envío y baja aceptados en el ambiente de pruebas; sin emisión real |
| Precios para DIGEMID | 🟡 | Catálogo oficial y revisión previa; falta el archivo mensual |
| Despliegue | 🟡 | Contenedores, HTTPS y respaldos cifrados preparados; sin uso real acreditado |
| Facturas y notas de crédito | ⬜ | |
| Transferencias entre sedes | ⬜ | |

## Capturas

*En preparación. Todas usarán datos ficticios.*

## Arquitectura

```mermaid
flowchart LR
    N["Navegador<br/>HTMX + JavaScript"] -->|HTTPS| W["Django<br/>páginas y API JSON"]
    subgraph M["Monolito modular"]
        W --> VE["Ventas"]
        W --> CO["Compras"]
        VE --> IN["Inventario"]
        CO --> IN
        VE -.->|"venta confirmada"| FA["Boletas"]
    end
    IN --> DB[("PostgreSQL")]
    VE --> DB
    CO --> DB
    FA --> DB
    T["Worker<br/>Huey"] -->|"boletas pendientes"| DB
    R[("Redis")] --- T
    T -->|"XML firmado"| S["SUNAT<br/>ambiente de pruebas"]
```

La venta y su boleta pendiente se guardan en la misma transacción. Un proceso aparte la firma y la envía, así que una caída de SUNAT no detiene la caja.

## Modelo de datos

Versión resumida. Las líneas continuas son claves foráneas; las punteadas, referencias por identificador sin clave foránea.

```mermaid
erDiagram
    BOTICA ||--o{ SEDE : tiene
    BOTICA ||--o{ USUARIO : tiene
    SEDE ||--o{ STOCK : guarda
    SEDE ||--o{ MOVIMIENTO : registra
    SEDE ||--o{ VENTA : realiza
    PRODUCTO ||..o{ PRESENTACION : "se vende como"
    PRODUCTO ||..o{ LOTE : "llega en"
    LOTE ||..o{ STOCK : "existencias por sede"
    LOTE ||..o{ MOVIMIENTO : historial
    VENTA ||--|{ LINEA_VENTA : contiene
    VENTA ||--o{ PAGO : recibe
    LINEA_VENTA ||--|{ CONSUMO_LOTE : descuenta
    LOTE ||..o{ CONSUMO_LOTE : "sale de"
    VENTA ||..o{ BOLETA : genera

    PRESENTACION {
        int factor "unidades que contiene"
        decimal precio_venta
    }
    LOTE {
        string numero
        date vence
        decimal costo_unitario
    }
    STOCK {
        int cantidad "nunca menor que 0"
    }
    MOVIMIENTO {
        string tipo
        int cantidad "con signo"
        int saldo_lote
    }
```

El stock se guarda siempre en unidades sueltas. Una caja de 10 es una presentación con factor 10.

## Tres decisiones técnicas

### 1. Aislamiento multi-tenant en la capa de acceso a datos

**Problema.** Todas las boticas comparten la base. Olvidar un filtro mostraría a una los datos de otra.

**Decisión.** Cada tabla de negocio lleva el identificador de su botica. El acceso normal a los datos exige un contexto que el servidor crea desde la sesión; sin él, la consulta falla en lugar de devolver todo. Nunca se acepta el identificador de botica que envíe el cliente.

**Costos.**
- La base no impide un cruce por sí sola: SQL directo o un acceso que evite esa capa puede saltarse el control.
- Cada consulta nueva necesita su prueba de aislamiento.
- Copiar o borrar los datos de una sola botica requirió herramientas propias.

**Alternativa.** Una base por botica aísla mejor, pero multiplica migraciones, respaldos y costo para negocios pequeños.

### 2. Concurrencia de stock con FEFO

**Problema.** Dos cajas pueden vender la última unidad a la vez. Además, debe salir primero el lote que vence antes (FEFO: *first expired, first out*).

**Decisión.** La venta es una sola transacción que bloquea filas en un orden fijo: primero la sede, después sus lotes.

```mermaid
sequenceDiagram
    participant A as Caja A
    participant P as PostgreSQL
    participant B as Caja B
    A->>P: Bloquea la sede y los lotes
    B->>P: Intenta vender lo mismo
    Note over B,P: Espera su turno
    A->>P: Descuenta el lote que vence antes y confirma
    P-->>B: Continúa con el stock actualizado
    P-->>B: Stock insuficiente, no se guarda nada
```

Los lotes vencidos quedan fuera, la base rechaza existencias negativas y repetir la misma solicitud devuelve la venta ya creada.

**Costos.**
- Las operaciones que mueven stock en una misma sede pasan de una en una. Lo acepté porque una botica tiene pocas cajas; con mucho más volumen habría que bloquear por producto.
- Todo código nuevo que mueva stock debe respetar el mismo orden o puede producir bloqueos mutuos.
- Estas pruebas necesitan PostgreSQL real y varios hilos, y son más lentas.

### 3. Monolito modular

**Problema.** Venta, stock y boleta deben guardarse juntos o no guardarse, y el proyecto lo mantiene una sola persona.

**Decisión.** Una aplicación y una base, divididas en módulos con dependencias en una sola dirección. Una herramienta revisa esa dirección en cada integración. Los módulos se avisan con eventos internos dentro de la misma transacción.

**Costos.**
- Todo se despliega y escala junto.
- Un error en quien recibe un evento también cancela la venta.
- Entre módulos de negocio no hay claves foráneas: ganan independencia, pero la base no garantiza esas referencias.

**Alternativa.** Con microservicios habría que coordinar transacciones distribuidas y operar más piezas sin una necesidad que lo justifique.

## Calidad

| Medida | Resultado |
|---|---|
| Pruebas automatizadas | **2262 aprobadas de 2262** (31 de diciembre de 2026) |
| Base de datos de las pruebas | PostgreSQL real, no un sustituto en memoria |
| Concurrencia | Última unidad en disputa, ventas repetidas y pagos simultáneos |
| Búsqueda de productos | Una prueba exige menos de 300 ms con 10 000 productos |
| Arquitectura | 4 contratos de dependencias y pruebas de estructura |
| Integración continua | Estilo, contratos y pruebas en cada subida |

**Seguridad:** bloqueo tras cinco intentos fallidos, permisos revisados en el servidor, auditoría de operaciones sensibles y certificados de facturación cifrados.

## Qué haría distinto

- **Una segunda barrera de aislamiento.** Añadiría políticas por fila (*row-level security*) en PostgreSQL para no depender solo de la aplicación.
- **Pruebas nombradas por comportamiento.** Muchas llevan el número de la tarea que las creó; agruparlas por regla de negocio facilitaría encontrarlas.
- **Varias sedes desde la primera pantalla.** Preparé los datos antes que la interfaz, y completarla ahora obliga a revisar vistas ya hechas.
- **Requisitos tributarios antes.** Las reglas de la boleta influyen en ventas, anulaciones y datos de la sede; las estudiaría antes de cerrar esos módulos.

## Mi rol

Proyecto personal de **Giovanni Silva**, estudiante de Ingeniería de Sistemas. Definí el alcance y las prioridades, decidí las reglas del negocio y probé el sistema con recorridos manuales.

Diseñé y programé con ayuda de asistentes de IA (Claude y Codex), con reglas de arquitectura escritas, revisión por tarea y pruebas automáticas como control.

**Contacto:** [github.com/GiovanniSilva14](https://github.com/GiovanniSilva14)
