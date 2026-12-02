# AtlasFlow: Real-Time Supply Chain Data Lakehouse
_______________________________________________________________________________________________________________________________________________________________________________________________________________________

![image](https://github.com/user-attachments/assets/7eaf09ef-3f5a-44ec-a128-eeda70ed0df2)
_______________________________________________________________________________________________________________________________________________________________________________________________________________________
![image](https://github.com/user-attachments/assets/3c737b15-0a2c-47cb-a4a9-8e5ffac2b0f2) ![image](https://github.com/user-attachments/assets/6b70cd0c-f337-4a8c-98bd-47bf2972221b) ![image](https://github.com/user-attachments/assets/afc9dd2e-1d38-4d7f-9253-b50123afdba2) ![image](https://github.com/user-attachments/assets/24e8f393-19be-4cd7-85ae-cce989e420bc) ![image](https://github.com/user-attachments/assets/26064b40-4fce-4310-b9bc-8894184c4da9) ![image](https://github.com/user-attachments/assets/e58379ed-35eb-41b4-8d12-47d7b5a5ada2) ![image](https://github.com/user-attachments/assets/b1da4a74-dd3e-48b4-ba99-704370642ba2)

Pipeline de datos en tiempo real para logística y supply chain

🚀 Ver Demo | 📊 Arquitectura | 🛠️ Stack Tecnológico

____________________________________________________________________________________________________________________________________________________________________________________________________________________________
## 🌐 ¿Qué es AtlasFlow?

AtlasFlow es un sistema de ingeniería de datos end-to-end que simula una Torre de Control Logística en tiempo real. Procesa eventos de envíos, inventarios y disrupciones de la cadena de suministro, transformándolos en insights accionables mediante una arquitectura moderna de Data Lakehouse.

___________________________________________________________________________________________________________________________________________________________________________________________________________________________
## 🎯El objetivo comercial

es ayudar a los equipos de operaciones logísticas a identificar retrasos en los envíos, escasez de inventario, interrupciones activas y envíos de alto riesgo a medida que cambian los datos operativos.

____________________________________________________________________________________________________________________________________________________________________________________________________________________________
##  💡El Problema que Resuelve

En la logística moderna, las empresas necesitan:

* Visibilidad en tiempo real del estado de envíos

* Detección temprana de disrupciones (retrasos, congestión portuaria)

* Monitoreo de inventario para prevenir quiebres de stock

* Dashboards ejecutivos para toma de decisiones

AtlasFlow demuestra cómo construir esto con tecnologías open-source de última generación

<br><br>

**Los tres dolores típicos que AtlasFlow ataca:**

| Dolor operativo | Consecuencia de negocio | Cómo lo resuelve AtlasFlow |
|-----------------|-------------------------|----------------------------|
| Visibilidad fragmentada por sistema (ERP, WMS, TMS, carrier) | Nadie tiene la foto completa de un envío hasta fin de mes | Tabla Gold unificada por shipment_id con estado, cliente, inventario, tracking y disrupciones |
| Reportes batch con horas de retraso | Decisiones reactivas, no predictivas |	Streaming CDC desde PostgreSQL → Kafka → Flink con checkpoints cada 10s |
| Inventario prometido que no existe (overselling) | Quiebres de stock y pérdida de confianza |	Cálculo de ATP (Available to Promise = on_hand − reserved − damaged) expuesto como flag en la torre de control |

<br><br>
**_El proyecto no es un ETL más: es un sistema de eventos donde cada cambio en la base operacional se propaga en segundos hasta el dashboard gerencial._**
_______________________________________________________________________________________________________________________________________________________________________________________________________________________

## 🏗️ Arquitectura del Sistema

<br><br>
## 📊 Diagrama de Flujo de Datos

```mermaid
flowchart TB
    subgraph GENERACIÓN["🎲 Generación de Datos"]
        GEN["🐍 Generador Python<br/>• 8 envíos ficticios<br/>• Eventos de tracking<br/>• Disrupciones logísticas"]
        PG["📦 PostgreSQL<br/>7 tablas operativas"]
    end

    subgraph CAPTURA["🔄 Captura de Cambios (CDC)"]
        DEB["⚡ Debezium<br/>Captura WAL de PostgreSQL"]
        KAFKA["📨 Apache Kafka<br/>Topic: atlasflow.cdc.v1"]
    end

    subgraph PROCESAMIENTO["⚙️ Procesamiento con Apache Flink"]
        BRONZE["🟠 Capa Bronze<br/>cdc_events<br/>Append-only"]
        SILVER["🔵 Capa Silver<br/>cdc_changes<br/>Normalización + Calidad"]
        GOLD["🟡 Capa Gold<br/>shipment_control_tower<br/>Estado actual consolidado"]
    end

    subgraph ALMACENAMIENTO["💾 Data Lakehouse"]
        ICEBERG["🧊 Apache Iceberg<br/>Formato de tabla ACID"]
        S3["☁️ RustFS (S3-compatible)<br/>Almacenamiento de objetos"]
    end

    subgraph CONSUMO["📊 Consumo y Visualización"]
        TRINO["🔍 Trino<br/>Motor de consultas distribuido"]
        SUPERSET["📈 Apache Superset<br/>Dashboards de negocio"]
        GRAFANA["📉 Grafana<br/>Monitoreo de plataforma"]
    end

    GEN --> PG
    PG --> DEB
    DEB --> KAFKA
    KAFKA --> BRONZE
    BRONZE --> SILVER
    SILVER --> GOLD
    BRONZE -.-> ICEBERG
    SILVER -.-> ICEBERG
    GOLD -.-> ICEBERG
    ICEBERG --> S3
    ICEBERG --> TRINO
    TRINO --> SUPERSET
    TRINO --> GRAFANA

    style GENERACIÓN fill:#1e3a8a,stroke:#3b82f6,color:#fff
    style CAPTURA fill:#0f766e,stroke:#14b8a6,color:#fff
    style PROCESAMIENTO fill:#7c2d12,stroke:#f97316,color:#fff
    style ALMACENAMIENTO fill:#581c87,stroke:#a855f7,color:#fff
    style CONSUMO fill:#1e40af,stroke:#60a5fa,color:#fff
    style BRONZE fill:#b45309,stroke:#f59e0b,color:#fff,stroke-width:3px
    style SILVER fill:#0f766e,stroke:#14b8a6,color:#fff,stroke-width:3px
    style GOLD fill:#a16207,stroke:#eab308,color:#fff,stroke-width:3px
```

<br><br>
<br><br>

### 🔁 Flujo de los datos

1. **PostgreSQL**: Almacena los datos operativos de clientes, pedidos, inventario, transportistas, envíos, eventos de seguimiento e incidencias.

2. **Generador de Python**: Crea eventos de seguimiento de referencia realistas y escenarios de fallos operativos. Todos los cambios generados se confirman primero en PostgreSQL.

3. **Debezium**: Captura los cambios de la base de datos desde PostgreSQL mediante replicación lógica y publica eventos CDC en Kafka.

4. **Apache Kafka**: Actúa como la capa central de transmisión de eventos. Los cambios de CDC empresariales se enrutan a un tema consolidado: atlasflow.cdc.v1.

5. **Bronce**: Un trabajo de transmisión de Flink ingiere los sobres CDC de Debezium sin procesar y los metadatos de Kafka en una tabla de Iceberg.

6. **Silver**: Un trabajo de transmisión de Flink analiza y normaliza los eventos CDC en una estructura común de historial de cambios.

7. **Oro**: Una transformación SQL de Flink que se ejecuta continuamente lee el historial de Silver CDC, crea las vistas del estado actual, calcula el riesgo de envío y escribe actualizaciones con clave en la tabla Gold Iceberg.

8. **Trino y Superset**: Trino consulta los datos de Iceberg y Superset proporciona el panel de control empresarial.

9. **Observabilidad**: Prometheus y Grafana supervisan la plataforma y su infraestructura.

<br><br>
<br><br>
![image](https://github.com/user-attachments/assets/39acdce3-18af-42d5-8df3-80bdb6e24763)

<br><br>

### 🏅 Arquitectura medallón

AtlasFlow implementa el patrón medallón estricto: cada capa tiene una responsabilidad clara y un contrato inmutable.


```mermaid
flowchart LR
    K["Kafka<br/>atlasflow.cdc.v1<br/>(Debezium JSON)"]

    subgraph BRONZE[" 🥉 BRONZE — aterrizaje crudo"]


        B1["bronze.cdc_events<br/>Iceberg v2 · append-only<br/>kafka_key, raw_payload,<br/>topic_name, partition,<br/>offset, kafka_timestamp,<br/>ingested_at = PROCTIME()"]

    end

    subgraph SILVER[" 🥈 SILVER — normalizado y validado"]


        S1["silver.cdc_changes<br/>Iceberg v2 · append-only<br/>55 columnas<br/>source_table, operation,<br/>entity_id, event_time,<br/>quality_status,<br/>+ 7 entidades aplanadas"]

    end

    subgraph GOLD[" 🥇 GOLD — estado actual de negocio"]


        G1["gold.shipment_control_tower<br/>Iceberg v2 · keyed por shipment_id<br/>estado unificado:<br/>envío + orden + cliente +<br/>carrier + inventario ATP +<br/>último tracking + disrupciones activas<br/>risk_level, inventory_shortage_flag,<br/>active_disruption_count"]

    end

    K --> B1
    B1 --> S1
    S1 --> G1

    style BRONZE fill:#cd7f32,color:#fff
    style SILVER fill:#c0c0c0,color:#000
    style GOLD fill:#ffd700,color:#000
```

La implementación actual mantiene intencionadamente la capa Silver sencilla. Puesto que, la transmisión de oro se hará sin mesas de plata adicionales.

No existen modelos de estado actual de Silver separados de ocho tablas. En cambio, Gold lee el historial de Silver CDC de solo adición y crea vistas temporales dentro de su consulta de transmisión para identificar los registros válidos más recientes para cada entidad de origen. Combina esos registros para construir el modelo de negocio a nivel de envío.

La tabla Gold utiliza shipment_idcomo clave y admite actualizaciones e inserciones en tiempo real, lo que permite actualizar una fila de envío existente a medida que llegan nuevos cambios operativos.

<br><br>

### 📝 Contrato por capa

| Capa | Tabla Iceberg | Tipo | Job Flink | Garantía |
|---|---|---|---|---|
| **Bronze** | `atlasflow.bronze.cdc_events` | v2 append-only | `atlasflow-bronze-cdc` | Aterrizaje fiel del payload Kafka con metadatos de partición/offset/timestamp |
| **Silver** | `atlasflow.silver.cdc_changes` | v2 append-only | `atlasflow-silver-cdc-normalize` | Una fila por evento CDC; `$.after.*` aplanado para las 7 entidades + `quality_status` VALID/INVALID |
| **Gold** | `atlasflow.gold.shipment_control_tower` | v2 keyed | `atlasflow-gold-control-tower-stream` | Estado actual por `shipment_id` reconstruido desde Silver; actualizaciones continuas |

<br><br>

### 📋 Reglas de calidad en Silver


quality_status = 'VALID' solo si:

raw_payload IS JSON OBJECT

source_table ∈ {customers, orders, inventory_balances, carriers, shipments, tracking_events, disruptions}

operation ∈ {c, r, u, d} (create, read-snapshot, update, delete)

Cualquier otra cosa se marca 'INVALID' y se conserva para auditoría — no se descarta.

<br><br>

### 🧰 Stack tecnológico

| Capa | Tecnología | Versión | Rol en AtlasFlow |
|---|---|---|---|
| **Fuente operacional** | PostgreSQL | 17.11 (bookworm) | DB transaccional con `wal_level=logical` y slot de replicación |
| **CDC** | Debezium Connect | 3.7.0.Final | Captura cambios vía `pgoutput`, publica a Kafka |
| **Bus de eventos** | Apache Kafka | 4.3.1 (KRaft, sin ZooKeeper) | Tópico único `atlasflow.cdc.v1` con 3 particiones |
| **Streaming** | Apache Flink | 1.20 (con Iceberg + Kafka connectors) | 3 jobs SQL: Bronze, Silver, Gold |
| **Formato de tabla** | Apache Iceberg | v2 tables | Lakehouse con time travel y evolución de schema |
| **Catálogo** | Iceberg REST Catalog | fixture (JDBC → SQLite) | Metadatos de tablas accesibles por Flink y Trino |
| **Almacenamiento de objetos** | RustFS | 1.0.0 | S3-compatible; bucket `/warehouse` para Iceberg |
| **Motor SQL federado** | Trino | 484 | Consulta Iceberg Gold desde Superset |
| **BI** | Apache Superset | 6.1.0 | Dashboards de la torre de control |
| **Métricas** | Prometheus | v3.15.1 | Scraping de Flink, Kafka y exporters |
| **Visualización de ops** | Grafana | 13.2.4 | Dashboard *AtlasFlow Platform Observability* |
| **Exporters** | Kafka Exporter, cAdvisor, Blackbox Exporter | — | Métricas de bus, contenedores y endpoints |
| **UI de Kafka** | Kafbat Kafka UI | v1.5.0 | Inspección de tópicos y consumidores |
| **Generador** | Python 3 + psycopg 3 | — | Simula la operación logística escribiendo en PostgreSQL |
| **Orquestación** | Docker Compose | v2 (sin version: en YAML) | Levanta y coordina los 17+ servicios del stack con health checks, redes y volúmenes |
| **Automatización** | PowerShell | 7+ (scripts .ps1) | Scripts de setup, deploy, registro de conectores y smoke tests |

<br><br>

### 📦 Modelo de datos operacional

La base atlasflow_ops contiene siete tablas que modelan la operación de una empresa de envíos multinacional:

```mermaid
erDiagram
    %% Relaciones principales (como en tu imagen)
    customers ||--o{ orders : "Realiza"
    orders ||--o{ shipments : "Genera"
    carriers ||--o{ shipments : "Transporta"
    shipments ||--o{ tracking_events : "Reporta"
    shipments ||--o{ disruptions : "Sufre"

    customers {
        varchar customer_id PK
        varchar customer_name
        varchar customer_segment
        char country_code
    }

    orders {
        varchar order_id PK
        varchar external_order_ref
        varchar customer_id FK
        varchar status
        varchar product_sku
        int quantity
        numeric order_value
        char currency
        timestamptz promised_delivery_at
    }

    shipments {
        varchar shipment_id PK
        varchar order_id FK
        varchar carrier_id FK
        varchar origin_warehouse_id
        varchar status
        timestamptz planned_arrival_at
        timestamptz actual_delivery_at
        int source_version
    }

    tracking_events {
        varchar event_id PK
        varchar shipment_id FK
        varchar event_type
        timestamptz event_time
        varchar location
        int delay_minutes
    }

    disruptions {
        varchar disruption_id PK
        varchar shipment_id FK
        varchar disruption_type
        varchar severity
        varchar location
        boolean active
    }

    inventory_balances {
        varchar warehouse_id PK
        varchar product_sku PK
        int on_hand_quantity
        int reserved_quantity
        int damaged_quantity
    }

    carriers {
        varchar carrier_id PK
        varchar carrier_name
        varchar service_level
        varchar home_region
        boolean active
    }
```
<br><br>

### 🗄️ Tablas de origen de PostgreSQL

Atlasflow_ops y contiene siete tablas de origen relacionadas.

| Tabla de origen | Descripción |
|-----------------|-------------|
| <mark>customers</mark> | Nombres de clientes, segmentos e información del país |
| <mark>orders</mark> | Detalles del pedido, código del producto, cantidad y plazos de entrega. |
| <mark>inventory_balances</mark> | Existencias de almacén, cantidades reservadas e inventario dañado. |
| <mark>carriers</mark> | Detalles del operador, niveles de servicio y regiones de origen |
| <mark>shipments</mark> | Estado del envío, pedidos asociados, transportistas y almacenes. |
| <mark>tracking_events</mark> | Hitos del envío, ubicaciones de seguimiento e información sobre retrasos. |
| <mark>disruptions</mark> | Interrupciones logísticas activas, gravedad y retraso previsto |

Estas tablas están relacionadas mediante claves primarias y claves foráneas, según corresponda. El generador de Python escribe en las tablas existentes en lugar de omitir PostgreSQL para publicar directamente en Kafka.

<br><br>

### 🔢 Datos sembrados (escenario base)

* **6 clientes:** EE. UU., Alemania, Singapur, Países Bajos, Australia y Canadá.

* **8 órdenes con SKUs:**  SKU-LAPTOP-A,  SKU-DOCK-A,  SKU-MONITOR-A,  SKU-HEADSET-A,  SKU-KEYBOARD-A.

* **3 almacenes:** WH-US-EAST **(NA-EAST)**, WH-EU-WEST **(EU-WEST)**, WH-APAC-SG **(APAC)**.

* **4 carriers:** Alpha (express/NA), Beta (standard/EU), Gamma (premium/GLOBAL), Delta (economy/APAC).

* **8 envíos:** SHP-001…SHP-008, con estados iniciales mixtos (in_transit, delayed, delivered, booked, planned).

<br><br>

### 🗼 Torre de control y KPIs

La tabla <mark>atlasflow.gold.shipment_control_tower</mark> es el corazón del proyecto. Cada fila representa el estado actual de un envío, uniendo:

* La orden y el cliente asociado.
  
* El carrier y el almacén de origen.

* El inventario disponible (ATP) para el SKU en ese almacén.

* El último evento de tracking registrado.

* Las disrupciones activas vinculadas.

* Métricas implementadas en Superset.

<br><br>

| Métrica | Expresión SQL | Significado de negocio |
|---|---|---|
| `total_shipments` | `COUNT(DISTINCT shipment_id)` | Volumen total monitoreado |
| `high_risk_shipments` | `SUM(CASE WHEN risk_level = 'HIGH' THEN 1 ELSE 0 END)` | Envíos que requieren intervención |
| `inventory_shortage_shipments` | `SUM(CASE WHEN inventory_shortage_flag = TRUE THEN 1 ELSE 0 END)` | Envíos cuyo inventario ATP no cubre la demanda |
| `active_disruption_links` | `SUM(COALESCE(active_disruption_count, 0))` | Suma de disrupciones activas por envío |

<br><br>

### Cálculo de ATP (Available to Promise)

Texto:

        ATP = on_hand_quantity − reserved_quantity − damaged_quantity


Cuando ATP < order.quantity, el envío se marca con inventory_shortage_flag = TRUE. El escenario sembrado deja 5 de 6 filas de inventario en déficit para que la torre de control sea accionable desde el primer momento.

<br><br>

| Almacén | SKU | on_hand | reserved | damaged | ATP | Demanda del envío |
|---|---|---|---|---|---|---|
| WH-US-EAST | SKU-LAPTOP-A | 120 | 85 | 2 | **33** | SHP-001 pide 40 |
| WH-US-EAST | SKU-KEYBOARD-A | 200 | 145 | 1 | **54** | SHP-006 pide 60 |
| WH-EU-WEST | SKU-LAPTOP-A | 100 | 20 | 5 | **75** | Cubre SHP-004 + SHP-008 |
| WH-EU-WEST | SKU-DOCK-A | 160 | 90 | 4 | **66** | SHP-002 pide 80 |
| WH-EU-WEST | SKU-HEADSET-A | 90 | 35 | 10 | **45** | SHP-005 pide 50 |
| WH-APAC-SG | SKU-MONITOR-A | 70 | 42 | 3 | **25** | SHP-003 pide 30 |

<br><br>

### ⛈️ Escenario demo: tormenta en Róterdam

El proyecto incluye un escenario reproducible que dispara una disrupción real en el pipeline.

**La historia**
El envío SHP-008 (orden ORD-008, cliente Rhine Valley Stores, SKU-LAPTOP-A, carrier Carrier Beta) viaja desde WH-EU-WEST hacia Alemania. De pronto, una congestión portuaria de 180 minutos en el Puerto de Róterdam detiene el contenedor. El gerente de operaciones lo ve en el dashboard antes de que el cliente reclame.

**Lo que ejecuta el generador** (--scenario fault-bundle)

En una sola transacción PostgreSQL:

1. Actualiza el envío SHP-008 a status = 'delayed', limpia actual_delivery_at, incrementa source_version.

2. Inserta un evento de tracking tipo exception, ubicación Port of Rotterdam, delay_minutes = 180.

3. Desactiva disrupciones duplicadas previas del mismo tipo para mantener idempotencia.

4. Upsert de la disrupción con ID estable DSP-DEMO-SHP-008: tipo port_congestion, severidad high, expected_delay_minutes = 180, active = TRUE.


**Propagación automática**

PostgreSQL (UPDATE + 2 INSERTs)
   
   └─→ Debezium captura los 3 cambios
        
        └─→ Kafka publica 3 eventos en atlasflow.cdc.v1
             
             └─→ Flink Bronze los aterriza
                  
                  └─→ Silver los normaliza
                       
                       └─→ Gold actualiza la fila de SHP-008:
                            
                            risk_level → HIGH
                            
                            active_disruption_count → 1
                            
                            inventory_shortage_flag → TRUE

PostgreSQL (UPDATE + 2 INSERTs)
   └─→ Debezium captura los 3 cambios
        └─→ Kafka publica 3 eventos en atlasflow.cdc.v1
             └─→ Flink Bronze los aterriza
                  └─→ Silver los normaliza
                       └─→ Gold actualiza la fila de SHP-008:
                            risk_level → HIGH
                            active_disruption_count → 1
                            inventory_shortage_flag → TRUE

![image](https://github.com/user-attachments/assets/bce32ff8-e47b-4e34-972e-2a8e813ec2f2)

⚠️ **Idempotencia clave:** el disruption_id es estable (DSP-DEMO-SHP-008) y se usa ON CONFLICT DO UPDATE, así el escenario puede ejecutarse N veces sin acumular disrupciones duplicadas. SHP-008 además nunca pasa a delivered en el generador baseline, para que el fault bundle siga siendo reutilizable.

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

