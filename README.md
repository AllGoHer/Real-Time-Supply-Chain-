# AtlasFlow: Real-Time Supply Chain Data Lakehouse
_______________________________________________________________________________________________________________________________________________________________________________________________________________________

![image](https://github.com/user-attachments/assets/7eaf09ef-3f5a-44ec-a128-eeda70ed0df2)
_______________________________________________________________________________________________________________________________________________________________________________________________________________________
![image](https://github.com/user-attachments/assets/3c737b15-0a2c-47cb-a4a9-8e5ffac2b0f2) ![image](https://github.com/user-attachments/assets/6b70cd0c-f337-4a8c-98bd-47bf2972221b) ![image](https://github.com/user-attachments/assets/afc9dd2e-1d38-4d7f-9253-b50123afdba2) ![image](https://github.com/user-attachments/assets/24e8f393-19be-4cd7-85ae-cce989e420bc) ![image](https://github.com/user-attachments/assets/26064b40-4fce-4310-b9bc-8894184c4da9) ![image](https://github.com/user-attachments/assets/e58379ed-35eb-41b4-8d12-47d7b5a5ada2) ![image](https://github.com/user-attachments/assets/b1da4a74-dd3e-48b4-ba99-704370642ba2)

Pipeline de datos en tiempo real para logística y supply chain

🚀 Ver Demo | 📊 Arquitectura | 🛠️ Stack Tecnológico

### 🎯 ¿Qué es AtlasFlow?

AtlasFlow es un sistema de ingeniería de datos end-to-end que simula una Torre de Control Logística en tiempo real. Procesa eventos de envíos, inventarios y disrupciones de la cadena de suministro, transformándolos en insights accionables mediante una arquitectura moderna de Data Lakehouse.


###  💡El Problema que Resuelve

En la logística moderna, las empresas necesitan:

* Visibilidad en tiempo real del estado de envíos

* Detección temprana de disrupciones (retrasos, congestión portuaria)

* Monitoreo de inventario para prevenir quiebres de stock

* Dashboards ejecutivos para toma de decisiones

AtlasFlow demuestra cómo construir esto con tecnologías open-source de última generación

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


![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

