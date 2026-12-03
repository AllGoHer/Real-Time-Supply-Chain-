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
___________________________________________________________________________________________________________________________________________________________________________________________________________________________
## ⛈️ Escenario demo: tormenta en Róterdam
___________________________________________________________________________________________________________________________________________________________________________________________________________________________
El proyecto incluye un escenario reproducible que dispara una disrupción real en el pipeline.

**La historia**
El envío SHP-008 (orden ORD-008, cliente Rhine Valley Stores, SKU-LAPTOP-A, carrier Carrier Beta) viaja desde WH-EU-WEST hacia Alemania. De pronto, una congestión portuaria de 180 minutos en el Puerto de Róterdam detiene el contenedor. El gerente de operaciones lo ve en el dashboard antes de que el cliente reclame.

**Lo que ejecuta el generador** (--scenario fault-bundle)

En una sola transacción PostgreSQL:

1. Actualiza el envío SHP-008 a status = 'delayed', limpia actual_delivery_at, incrementa source_version.

2. Inserta un evento de tracking tipo exception, ubicación Port of Rotterdam, delay_minutes = 180.

3. Desactiva disrupciones duplicadas previas del mismo tipo para mantener idempotencia.

4. Upsert de la disrupción con ID estable DSP-DEMO-SHP-008: tipo port_congestion, severidad high, expected_delay_minutes = 180, active = TRUE.

___________________________________________________________________________________________________________________________________________________________________________________________________________________________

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



⚠️ **Idempotencia clave:** el disruption_id es estable (DSP-DEMO-SHP-008) y se usa ON CONFLICT DO UPDATE, así el escenario puede ejecutarse N veces sin acumular disrupciones duplicadas. SHP-008 además nunca pasa a delivered en el generador baseline, para que el fault bundle siga siendo reutilizable.

___________________________________________________________________________________________________________________________________________________________________________________________________________________________

### 📂 Estructura del repositorio

atlasflow-logistics-pipeline/
├── compose.yaml                          # Orquestación Docker de los 13 servicios
├── .env.example                          # Plantilla de variables de entorno
├── docker/
│   └── postgres/
│       └── init/
│           ├── 00-atlasflow-bootstrap.sh # Rol CDC + base atlasflow_ops
│           └── 10-atlasflow-schema.sql   # DDL + seed data + grants
├── connectors/
│   └── postgres-cdc-connector.json       # Configuración Debezium (RegexRouter)
├── infra/
│   ├── flink/
│   │   └── Dockerfile                    # Imagen Flink + Iceberg + Kafka connectors
│   ├── trino/
│   │   └── catalog/
│   │       └── atlasflow.properties      # Catálogo Iceberg en Trino
│   ├── superset/
│   │   └── Dockerfile                    # Superset 6.1 con config AtlasFlow
│   └── observability/
│       ├── prometheus/prometheus.yml
│       ├── blackbox/blackbox.yml
│       └── grafana/provisioning/
├── sql/
│   ├── bronce/                           # Plantillas SQL Flink (Bronze)
│   ├── silver/                           # Plantillas SQL Flink (Silver)
│   ├── gold/                             # Plantilla SQL Flink (Gold stream)
│   └── atlasflow_queries.sql             # Consultas de validación en Trino
├── runtime/
│   ├── bronze/                           # Jobs Flink compilados (Bronze)
│   ├── silver/                           # Jobs Flink compilados (Silver)
│   └── gold/                             # Jobs Flink compilados (Gold)
├── generators/
│   └── generate_logistics_data.py        # Generador de eventos logísticos
├── scripts/
│   ├── prepare-local-env.ps1             # Preparación del entorno local
│   ├── create-connect-topics.ps1         # Creación de tópicos Kafka
│   ├── setup-cdc-publications.ps1        # Publicación PostgreSQL para Debezium
│   ├── register-debezium-connectors.ps1  # Registro del connector CDC
│   ├── submit-streaming-stage.ps1        # Submit de jobs Flink por etapa
│   ├── start-gold-stream.ps1             # Arranque del Gold stream
│   ├── smoke-test-atlasflow.py           # Test end-to-end de salud
│   ├── wait-for-cdc-snapshot.py          # Espera al snapshot inicial Debezium
│   └── wait-for-demo-events.py           # Espera a eventos del fault bundle
└── README.md                             # Este documento

___________________________________________________________________________________________________________________________________________________________________________________________________________________________
#### ✅ Requisitos previos

| Componente | Versión mínima | Notas |
|---|---|---|
| Docker Desktop / Engine | 24.x | Con plugin Compose v2 |
| RAM disponible | 12 GB | El stack completo (Flink JM+TM, Superset, Trino, Kafka, PG, Grafana) es exigente |
| Disco libre | 5 GB | Imágenes + volúmenes RustFS y checkpoints |
| Python | 3.10+ | Solo para el generador y los scripts de espera |
| PowerShell o Bash | — | Los scripts `.ps1` están orientados a Windows; en macOS/Linux usar equivalentes bash |

___________________________________________________________________________________________________________________________________________________________________________________________________________________________

## 🔥 Características clave
___________________________________________________________________________________________________________________________________________________________________________________________________________________________

### 1. Generación de datos operativos

* Los clientes sintéticos, los pedidos, el inventario, los transportistas y los envíos se inicializan en PostgreSQL.

* Los eventos de seguimiento de referencia simulan la actividad de envío normal.

* La generación de paquetes de fallas crea un envío retrasado, una excepción de seguimiento y una interrupción activa del puerto.

* El estado del envío está sincronizado con los eventos de seguimiento generados.

* Los valores de inventario están diseñados para demostrar la escasez en múltiples regiones de almacenamiento.

* La generación de líneas de base continuas opcionales puede producir actualizaciones operativas recurrentes.

### 2. Cambiar la captura de datos

* Replicación lógica de PostgreSQL usandopgoutput .

* Conector PostgreSQL Debezium.

* Un tema consolidado de los CDC empresariales:atlasflow.cdc.v1 .

* Instantánea inicial seguida de cambios continuos en la base de datos.

### 3. Capa de bronce

* Ingestión continua de Kafka mediante Flink SQL.

* Los sobres de Debezium crudos se almacenan en Iceberg.

* Se conservan los metadatos de tema, partición, desplazamiento e ingestión de Kafka.
  
### 4. Capa de plata

* Procesamiento continuo de datos de Bronze Iceberg.

* Extracción y normalización de JSON.

* Identificadores de entidades comunes e información de la tabla fuente.

* Tipos de operaciones y etiquetas de calidad de datos.

* Anexar solo el historial de cambios de los CDC enatlasflow.silver.cdc_changes .

### 5. Capa de oro

* Transformación de transmisión de Flink de larga duración.

* Reconstrucción del estado actual a partir de la historia de Silver CDC.

* Uniones entre clientes, pedidos, inventario, transportistas, envíos, seguimiento de eventos e interrupciones.

* El iceberg con llave se eleva usandoshipment_id .

* Clasificación del riesgo de envío y explicación del riesgo primario.

* Datos comerciales a nivel de envío actualizados continuamente.

### 6. Panel de control de la torre de control logístico

El conjunto de datos Gold impulsa el panel Superset, que puede incluir:

* Envíos totales

* Envíos de alto riesgo

* Envíos por escasez de inventario

* Enlaces de interrupción activa

* Distribución de envíos por nivel de riesgo

* Envíos de alto riesgo por transportista

* Escasez de inventario por región de almacenamiento

* Cola de atención de envío con el principal motivo de riesgo

### 7. Observabilidad

* Colección de métricas de Prometheus.

* Panel de control de observabilidad de la plataforma Grafana.

* Interfaz de usuario de Kafka para inspección de temas y mensajes.

* Panel de control de Flink para transmitir el estado del trabajo.

* Comprobaciones del estado del servicio Docker.

___________________________________________________________________________________________________________________________________________________________________________________________________________________________
## 🚦 Modelo de negocio del oro y clasificación de riesgos
___________________________________________________________________________________________________________________________________________________________________________________________________________________________

La tabla `Goldatlasflow.gold.shipment_control_tower` contiene un registro clave por envío.

Reúne:

* Identificadores de envío y pedido

* Información del cliente y del transportista

* Región del almacén y país de destino

* SKU del producto y cantidad del pedido

* Inventario disponible para prometer

* Último tipo, hora y ubicación del evento de seguimiento

* Minutos de retraso en el seguimiento

* Recuento de interrupciones activas y retraso de interrupciones esperado

* Bandera de escasez de inventario

* Nivel de riesgo y motivo principal del riesgo

* Actualizar marca de tiempo e identificador de transmisión
<br><br>


**Clasificación de riesgos**

La transformación actual del Oro aplica la siguiente prioridad:


| Nivel de riesgo | Condiciones |
|-----------------|-------------|
| ALTO	| El estado del envío es retrasado o excepcional; el seguimiento informa una excepción crítica; existe una interrupción activa; o el inventario disponible está por debajo de la cantidad del pedido |
| BAJO	| Se entrega el estado del envío, siempre que no se aplique ninguna condición de riesgo de mayor prioridad |
| MEDIO	| El último evento de seguimiento informa un retraso y no se aplica ninguna condición de mayor prioridad |
| MIRAR	| No se detecta ninguna señal de riesgo de mayor prioridad |

La `primary_risk_reason` columna explica la primera condición de riesgo aplicable. Esto permite a los equipos de operaciones priorizar los envíos y comprender por qué requieren atención.

___________________________________________________________________________________________________________________________________________________________________________________________________________________________

## 🚀 Ejecución del proyecto

✅ **Requisitos previos**

| Componente | Versión mínima | Notas |
|---|---|---|
| Docker Desktop / Engine | 24.x | Con plugin Compose v2 |
| RAM disponible | 12 GB | El stack completo (Flink JM+TM, Superset, Trino, Kafka, PG, Grafana) es exigente |
| Disco libre | 5 GB | Imágenes + volúmenes RustFS y checkpoints |
| Python | 3.10+ | Solo para el generador y los scripts de espera |
| PowerShell o Bash | — | Los scripts `.ps1` están orientados a Windows; en macOS/Linux usar equivalentes bash |

**Paquetes Python del generador**
bash:

        pip install "psycopg[binary]"

El generador implementa su propio load_dotenv() y no depende de python-dotenv.

<br><br>

### ⚡ Puesta en marcha rápida ⚡

1️⃣ **Clonar el Repositorio**

Powershell:

            git clone https://github.com/AllGoHer/Real-Time-Supply-Chain.git
            cd atlasflow_logistics

<br><br>

2️⃣ **Preparar el Entorno Local**

Powershell:

            # Crear entorno virtual Python
            python -m venv .venv
            
            # Activar entorno virtual
            # Windows:
            .venv\Scripts\activate
            # Linux/Mac:
            source .venv/bin/activate
            
            # Instalar dependencias
            pip install -r requirements.txt
            
            # Permitir ejecución de scripts (Windows)
            Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
            
            # Preparar entorno local (crea .env y estructura)
            .\scripts\prepare-local-env.ps1

<br><br>

3️⃣ **Configurar Variables de Entorno**

Powershell:

            # Copiar plantilla de .env
            Copy-Item .env.example .env
            
            # Editar .env y reemplaza todos los valores CHANGE_ME_* con valores reales
            # Generar contraseñas seguras con PowerShell:
            -join ((48..57) + (65..90) + (97..122) | Get-Random -Count 32 | ForEach-Object {[char]$_})

<br><br>

**Variables críticas a configurar:**

* POSTGRES_PASSWORD - Contraseña de PostgreSQL.

* CDC_PASSWORD - Contraseña del rol CDC.
  
* RUSTFS_ACCESS_KEY y RUSTFS_SECRET_KEY - Credenciales S3.
  
* SUPERSET_ADMIN_PASSWORD - Contraseña de admin de Superset.

* GRAFANA_ADMIN_PASSWORD - Contraseña de admin de Grafana.

<br><br>

4️⃣ **Levantar la Infraestructura**

Powershell:

docker compose up -d --build

Esto levanta 13 servicios: PostgreSQL, Kafka, Debezium Connect, RustFS, Iceberg REST, Flink JobManager + TaskManager, Trino, Superset (+ su DB y init), Prometheus, Grafana, Kafka UI y los exporters.

<mark>**Importante**</mark>: Los scripts de inicialización de PostgreSQL se ejecutan automáticamente cuando se crea por primera vez el volumen de datos de PostgreSQL. Los volúmenes Docker existentes preservan sus datos.

___________________________________________________________________________________________________________________________________________________________________________________________________________________________
## 🎮 Uso del Sistema

### 📊 Acceso a Interfaces Web

| Servicio | URL | Credenciales |
|----------|-----|--------------|
| PostgreSQL | localhost:55432 | Sin autenticación |
| Apache Kafka | localhost:9092 | Sin autenticación |
| API de conexión de Kafka | http://localhost:8083/connectors | Sin autenticación |
| Kafka UI | http://localhost:8090 | Sin autenticación |
| API de almacenamiento de objetos RustFS |	http://localhost:9000 | Sin autenticación |
| Catálogo REST de Iceberg | http://localhost:18181/v1/config | Sin autenticación |
| Apache Flink | http://localhost:8081 | Sin autenticación |
| Trino | http://localhost:18080 | Usuario: atlasadmin |
| Apache Superset | http://localhost:8088 | atlasadmin / SUPERSET_ADMIN_PASSWORD |
| Grafana | http://localhost:3000 | atlasadmin / GRAFANA_ADMIN_PASSWORD |
| Prometheus | http://localhost:9090 | Sin autenticación |


___________________________________________________________________________________________________________________________________________________________________________________________________________________________
### 🔄 Flujo de Trabajo Completo

**Paso 1: Crear Topics de Kafka**

Powershell:

            .\scripts\create-connect-topics.ps1

<br><br>
**Paso 2: Configurar Publicaciones CDC**

Powershell:

            .\scripts\setup-cdc-publications.ps1

<br><br>

**Paso 3: Registrar Conector Debezium**

Powershell:

        .\scripts\register-debezium-connectors.ps1

<br><br>

**Paso 4: Lanzar los jobs Flink por etapas** 

* **Iniciar Capa Bronze**

Powershell:

        .\scripts\submit-streaming-stage.ps1 -Stage Bronze

**Verificar en Flink UI**: Deberías ver `atlasflow-bronze-cdc` en estado **RUNNING**.

* **Esperar Snapshot Inicial**

Powershell:

        .\.venv\Scripts\python.exe .\scripts\wait-for-cdc-snapshot.py --table atlasflow.bronze.cdc_events --minimum-rows 34 --timeout 60


Este script espera hasta que Debezium complete el snapshot inicial de PostgreSQL (34 filas de las 7 tablas).


* **Iniciar Capa Silver**

Powershell:

            .\scripts\submit-streaming-stage.ps1 -Stage Silver

**Verificar en Flink UI**: Deberías ver `atlasflow-silver-cdc-normalize` en estado **RUNNING**.


* **Esperar Snapshot**

Powershell:

python ./scripts/wait-for-cdc-snapshot.py --table atlasflow.silver.cdc_changes --minimum-rows 34 --timeout 60


* **Iniciar Capa Gold**

Powershell:

            .\scripts\start-gold-stream.ps1


**Verificar en Flink UI**: Deberías ver `atlasflow-gold-control-tower-stream` en estado **RUNNING**.

<br><br>

**5. Validar el pipeline end-to-end**

Powershell:

            .\.venv\Scripts\python.exe .\scripts\smoke-test-atlasflow.py


Resultado esperado:

                    PASS | PostgreSQL: TCP localhost:55432 accepts connections
                    PASS | Kafka: TCP localhost:9092 accepts connections
                    PASS | Kafka Connect: HTTP 200 http://localhost:8084/connectors
                    PASS | Kafka UI: HTTP 200 http://localhost:8090/actuator/health
                    PASS | Iceberg REST: HTTP 200 http://localhost:18181/v1/config
                    PASS | Flink: HTTP 200 http://localhost:8081/overview
                    PASS | Trino: HTTP 200 http://localhost:18080/v1/info
                    PASS | Superset: HTTP 200 http://localhost:8088/health
                    PASS | Prometheus: HTTP 200 http://localhost:9090/-/ready
                    PASS | Grafana: HTTP 200 http://localhost:3000/api/health
                    PASS | Debezium: one Debezium connector and its task are RUNNING
                    PASS | Flink jobs: Bronze, Silver CDC, Silver models, and Gold streaming jobs are RUNNING
                    PASS | Gold table query: query completed; row_count=8

                    Smoke-test summary: 13 passed, 0 failed


<br><br>

**Paso 6: Conectar Superset a Trino**

1. Abrir http://localhost:8088

2. Ir a **Settings → Database Connections**

3. Click en **+ Database**

4. Seleccionar **Trino**

5. Usar URI: `trino://atlasflow@trino:8080/atlasflow/gold`

6. Click **Test Connection** y luego **Connect**

<br><br>

**Paso 7: Crear Dashboards**

1. Ir a **Datasets → + Dataset**

2. Seleccionar tabla `shipment_control_tower`

3. Click **Create and Explore Dataset**.

4. Agregar métricas personalizadas (ver sección de métricas abajo).

5. Crear gráficos y dashboards.

___________________________________________________________________________________________________________________________________________________________________________________________________________________________
### 📈 Métricas de Negocio

Métricas para Superset

| Métrica | Expresión SQL | Descripción |
|---------|---------------|-------------|
| total_shipments | COUNT(DISTINCT shipment_id) | Total de envíos activos |
| high_risk_shipments | SUM(CASE WHEN risk_level = 'HIGH' THEN 1 ELSE 0 END) | Envíos en riesgo alto |
| inventory_shortage_shipments | SUM(CASE WHEN inventory_shortage_flag = TRUE THEN 1 ELSE 0 END) | Envíos con quiebre de inventario |
| active_disruption_links | SUM(COALESCE(active_disruption_count, 0)) | Total de disrupciones activas |

<br><br>

**Visualizaciones Recomendadas**

1. **Mapa de calor de riesgos** - Distribución geográfica de envíos por nivel de riesgo.

2. **Serie temporal de disrupciones** - Evolución de incidentes logísticos.

3. **KPIs de inventario** - Stock disponible vs. reservado por almacén.

4. **Timeline de envíos** - Estado actual de cada shipment con alertas.

___________________________________________________________________________________________________________________________________________________________________________________________________________________________
### 🎲 Generador de eventos logísticos

El script generators/generate_logistics_data.py es el motor que simula la operación. Escribe únicamente en PostgreSQL; Debezium hace el resto.

**Escenarios Disponibles**

<br><br>

🟢 **Baseline (Operación Normal)**

Powershell:

            .\.venv\Scripts\python.exe .\generators\generate_logistics_data.py --scenario baseline --count 12 --seed 7



**Qué hace:**

* Genera 12 eventos de tracking distribuidos en los 8 envíos.

* Sincroniza el estado del envío con el evento generado.

* Ajusta cantidades de inventario si es necesario.

* No genera eventos "delivered" para envíos con quiebre de inventario.

  <br><br>
  
🔴 **Fault-Bundle (Simulación de Disrupción)**

Powershell:

            .\.venv\Scripts\python.exe .\generators\generate_logistics_data.py --scenario fault-bundle

**Qué hace:**

* Actualiza SHP-008 a estado "delayed".
  
* Inserta evento de tracking tipo "exception" en Puerto de Rotterdam.

* Crea disrupción activa de congestión portuaria (180 minutos de retraso).
  
* Usa ID estable para evitar duplicados en ejecuciones repetidas.

 <br><br>
 
🔵 **Modo Continuo (Demo en Vivo)**

Powershell:

            .\.venv\Scripts\python.exe .\generators\generate_logistics_data.py --scenario baseline --continuous --count 4 --interval-seconds 30 --seed 7

**Qué hace:**

* Genera 4 eventos cada 30 segundos.

* Ideal para demostrar actualizaciones en tiempo real en dashboards.
  
* Presiona Ctrl+C para detener.
  
**Lógica de Generación Inteligente**.
  
El generador implementa reglas de negocio realistas:

✅ **Envíos entregados** permanecen entregados (no generan nuevos eventos).

✅ **Envíos retrasados** continúan reportando delays.

✅ **SHP-008** se mantiene no-terminal para reutilizar el fault-bundle.

✅ **Quiebres de inventario** previenen eventos "delivered" prematuros.

✅ **Transacciones atómicas** en PostgreSQL garantizan consistencia.

<br><br>

### Parámetros

| Flag | Tipo | Default | Descripción |
|---|---|---|---|
| `--scenario` | `baseline` \| `fault-bundle` | `baseline` | Tipo de evento a generar |
| `--count` | int (1–500) | 12 | Eventos de tracking por batch baseline |
| `--seed` | int | 7 | Semilla para reproducibilidad |
| `--continuous` | flag | off | Repite batches baseline hasta Ctrl+C |
| `--interval-seconds` | float (≥1) | 30 | Pausa entre batches en modo continuo |

<br><br>

### Máquina de estados del generador

El generador mantiene coherencia entre el estado del envío y el último evento de tracking:

* delivered → permanece entregado (no se regenera).

* delayed / exception → sigue reportando delays.

* SHP-008 → pesos [in_transit:5, arrived_facility:3, delay:2], nunca delivered (preserva el fault bundle).

* Envíos con faltante de inventario → nunca pasan a delivered (un envío completado no debería verse accionable en Gold).

status_for_event() traduce el último evento al estado del envío: delay → delayed, delivered → delivered, resto → in_transit. synchronize_shipment_status() actualiza la fila solo cuando algo cambió, e incrementa source_version.

<br><br>

### Tests de humo

* `smoke-test-atlasflow.py` — verifica end-to-end: conectividad, jobs Flink en RUNNING, tabla Gold consultable. Sus modos de fallo típicos son FAIL | Gold table query o FAIL | Flink jobs, que indican que el snapshot inicial CDC aún no ha propagado.

* `wait-for-cdc-snapshot.py` — bloquea hasta que una tabla Iceberg tenga ≥ N filas (espera el snapshot inicial de Debezium).

* `wait-for-demo-events.py` — bloquea hasta que los eventos del fault bundle sean visibles en Silver.

<br><br>

### Dashboard de observabilidad

Grafana expone el dashboard AtlasFlow Platform Observability con métricas de:

* **Flink**: throughput, checkpoint latency, backpressure, jobs running.

* **Kafka**: lag por partición, consumo del grupo atlasflow-bronze-v1.

* **Contenedores**: CPU, memoria, red (vía cAdvisor).

* **Endpoints**: probes de salud (vía Blackbox Exporter).

<br><br>

### Consulta de validación en Trino 

sql:

    -- Verificar estado actual de la torre de control
    SELECT shipment_id,
           shipment_status,
           risk_level,
           inventory_shortage_flag,
           active_disruption_count,
           tracking_event_type,
           tracking_location
    FROM atlasflow.gold.shipment_control_tower
    WHERE risk_level = 'HIGH'
    ORDER BY active_disruption_count DESC;

<br><br>

## 📊 Panel de control

El panel comercial principal está integrado en Apache Superset y utiliza la conexión Trino a la tabla Gold Iceberg.

Conjunto de datos de oro:

`atlasflow.gold.shipment_control_tower`

El panel de control debe enfatizar el riesgo de envío y las acciones operativas.

Visualizaciones sugeridas:

1. Envíos totales — Número grande

2. Envíos de alto riesgo — gran número

3. Escasez de inventario — Número grande

4. Enlaces de interrupción activa — Número grande

5. Distribución de envíos por nivel de riesgo — Tabla de anillos

6. Envíos de alto riesgo por transportista — gráfico de barras horizontales

7. Escasez de inventario por región de almacén — gráfico de barras

8. Envíos que requieren atención — Tabla

La tabla debe resaltar los envíos ALTOS y MEDIOS y mostrar información `primary_risk_reason` sobre retrasos en el seguimiento, escasez de inventario e interrupciones.

![image](https://github.com/user-attachments/assets/9b06fd01-f1e9-4c45-8b86-860927e3bb6f)

<br><br>

## 🔐 Notas de seguridad y uso

* Este es un entorno educativo y de demostración local.

* No exponga los servicios públicamente sin una configuración de seguridad adecuada.

* Manténgase.env privado y nunca confirme credenciales o contraseñas.

* No reutilice credenciales de desarrollo local en otros entornos.

* No elimine los volúmenes de Docker a menos que desee eliminar intencionalmente los datos del proyecto almacenados.

* El comportamiento del trabajo de transmisión debe verificarse en el entorno Docker local.

<br><br>

## 🤝 Contribuciones

Este proyecto es una adaptación educativa del tutorial original de Data with Jay. Las contribuciones son bienvenidas:

* Fork el repositorio.

* Crea una rama feature (git checkout -b feature/AmazingFeature).

* Commit tus cambios (git commit -m 'Add some AmazingFeature').

* Push a la rama (git push origin feature/AmazingFeature).

* Abre un Pull Request.
<br><br>
  
## 📝 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT. Ver LICENSE para más detalles.

<br><br>

## 🙌 Créditos

Este proyecto está construido sobre la base del excelente repositorio AtlasFlow-Logistics-Pipeline de Jaya Chandra Kadiveti. El diseño arquitectónico, las decisiones de stack, el manual de desarrollo paso a paso y la narrativa de este README son adaptación y reescritura propia orientada a valor de negocio.

Agradezco al autor original por compartir un caso de uso tan completo y realista de streaming + lakehouse.

<br><br>

## 📧 Contacto

Allan Gonzales - allgoher007@gmail.com 
Repositorio: https://github.com/AllGoHer/Real-Time-Supply-Chain


⭐ **Si este proyecto te fue útil, considera darle una estrella en GitHub!
Hecho con ❤️ y mucho ☕ para la comunidad de Data Engineering**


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

