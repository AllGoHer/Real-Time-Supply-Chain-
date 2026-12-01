# AtlasFlow: Real-Time Supply Chain Data Lakehouse
_______________________________________________________________________________________________________________________________________________________________________________________________________________________

![image](https://github.com/user-attachments/assets/7eaf09ef-3f5a-44ec-a128-eeda70ed0df2)
_______________________________________________________________________________________________________________________________________________________________________________________________________________________
![image](https://github.com/user-attachments/assets/3c737b15-0a2c-47cb-a4a9-8e5ffac2b0f2) ![image](https://github.com/user-attachments/assets/6b70cd0c-f337-4a8c-98bd-47bf2972221b) ![image](https://github.com/user-attachments/assets/afc9dd2e-1d38-4d7f-9253-b50123afdba2) ![image](https://github.com/user-attachments/assets/24e8f393-19be-4cd7-85ae-cce989e420bc) ![image](https://github.com/user-attachments/assets/26064b40-4fce-4310-b9bc-8894184c4da9) ![image](https://github.com/user-attachments/assets/e58379ed-35eb-41b4-8d12-47d7b5a5ada2) ![image](https://github.com/user-attachments/assets/b1da4a74-dd3e-48b4-ba99-704370642ba2)

Pipeline de datos en tiempo real para logística y supply chain

🚀 Ver Demo | 📊 Arquitectura | 🛠️ Stack Tecnológico

## 🌐 ¿Qué es AtlasFlow?

AtlasFlow es un sistema de ingeniería de datos end-to-end que simula una Torre de Control Logística en tiempo real. Procesa eventos de envíos, inventarios y disrupciones de la cadena de suministro, transformándolos en insights accionables mediante una arquitectura moderna de Data Lakehouse.

## 🎯El objetivo comercial

es ayudar a los equipos de operaciones logísticas a identificar retrasos en los envíos, escasez de inventario, interrupciones activas y envíos de alto riesgo a medida que cambian los datos operativos.

##  💡El Problema que Resuelve

En la logística moderna, las empresas necesitan:

* Visibilidad en tiempo real del estado de envíos

* Detección temprana de disrupciones (retrasos, congestión portuaria)

* Monitoreo de inventario para prevenir quiebres de stock

* Dashboards ejecutivos para toma de decisiones

AtlasFlow demuestra cómo construir esto con tecnologías open-source de última generación

**Los tres dolores típicos que AtlasFlow ataca:**

| Dolor operativo | Consecuencia de negocio | Cómo lo resuelve AtlasFlow |
|-----------------|-------------------------|----------------------------|
| Visibilidad fragmentada por sistema (ERP, WMS, TMS, carrier) | Nadie tiene la foto completa de un envío hasta fin de mes | Tabla Gold unificada por shipment_id con estado, cliente, inventario, tracking y disrupciones |
| Reportes batch con horas de retraso | Decisiones reactivas, no predictivas |	Streaming CDC desde PostgreSQL → Kafka → Flink con checkpoints cada 10s |
| Inventario prometido que no existe (overselling) | Quiebres de stock y pérdida de confianza |	Cálculo de ATP (Available to Promise = on_hand − reserved − damaged) expuesto como flag en la torre de control |

**_El proyecto no es un ETL más: es un sistema de eventos donde cada cambio en la base operacional se propaga en segundos hasta el dashboard gerencial._**
_______________________________________________________________________________________________________________________________________________________________________________________________________________________

## 🏗️ Arquitectura del Sistema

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

#### Flujo de los datos

1. **PostgreSQL**: Almacena los datos operativos de clientes, pedidos, inventario, transportistas, envíos, eventos de seguimiento e incidencias.

2. **Generador de Python**: Crea eventos de seguimiento de referencia realistas y escenarios de fallos operativos. Todos los cambios generados se confirman primero en PostgreSQL.

3. **Debezium**: Captura los cambios de la base de datos desde PostgreSQL mediante replicación lógica y publica eventos CDC en Kafka.

4. **Apache Kafka**: Actúa como la capa central de transmisión de eventos. Los cambios de CDC empresariales se enrutan a un tema consolidado: atlasflow.cdc.v1.

5. **Bronce**: Un trabajo de transmisión de Flink ingiere los sobres CDC de Debezium sin procesar y los metadatos de Kafka en una tabla de Iceberg.

6. **Silver**: Un trabajo de transmisión de Flink analiza y normaliza los eventos CDC en una estructura común de historial de cambios.

7. **Oro**: Una transformación SQL de Flink que se ejecuta continuamente lee el historial de Silver CDC, crea las vistas del estado actual, calcula el riesgo de envío y escribe actualizaciones con clave en la tabla Gold Iceberg.

8. **Trino y Superset**: Trino consulta los datos de Iceberg y Superset proporciona el panel de control empresarial.

9. **Observabilidad**: Prometheus y Grafana supervisan la plataforma y su infraestructura.

![image](https://github.com/user-attachments/assets/39acdce3-18af-42d5-8df3-80bdb6e24763)

### 🏅 Arquitectura medallón
AtlasFlow implementa el patrón medallón estricto: cada capa tiene una responsabilidad clara y un contrato inmutable.

![image](https://github.com/user-attachments/assets/2e12acd2-5bbb-4ead-a6b4-a98bb71d31c8)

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


### 🗄️ Tablas de origen de PostgreSQL

La base de datos operativa se denomina atlasflow_ops y contiene siete tablas de origen relacionadas.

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


![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

