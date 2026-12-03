<img width="2418" height="1255" alt="image" src="https://github.com/user-attachments/assets/c12c0bfb-39fd-48ac-a2b8-6de4fd5f604e" />![image](https://github.com/user-attachments/assets/315d6c12-62ba-43bf-8806-8a2d676dc154)

1.	Creamos una carpeta, la cual llamaremos Atlas_Flow_Logistics
2.	Descarga del repositorio https://github.com/AllGoHer/Real-Time-Supply-Chain los siguientes archivos.


![image](https://github.com/user-attachments/assets/ea00140c-e5ea-48b0-91eb-8184793788b9)

3.	Dentro de la carpeta Atlas_Flow_Logisctics crea la carpeta docker y, dentro de la carpeta docker crea la carpeta postgres y, dentro de postgres crea la carpeta init.


![image](https://github.com/user-attachments/assets/3ef96581-6efe-4dd1-b043-272076848527)

4.	Abrimos VSCode y creamos el archivo 00-atlasflow-bootstrap y lo guardamos en la carpeta init que creamos en el paso anterior. Antes de guardar la carpeta, poner al final del nombre .sh

![image](https://github.com/user-attachments/assets/5a8495e7-05cd-4a5c-9881-9c3005186897)

![image](https://github.com/user-attachments/assets/b4a37276-a583-4b95-bf23-081617ca6705)

![image](https://github.com/user-attachments/assets/fc9d4dbe-e407-461a-ab40-8e700f11c957)

Código:

#!/bin/bash
set -euo pipefail

# The CDC role is created separately so Debezium can read PostgreSQL's WAL.
psql --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" \
  -v ON_ERROR_STOP=1 -v cdc_password="$CDC_PASSWORD" <<'SQL'
CREATE ROLE atlasflow_cdc WITH LOGIN REPLICATION PASSWORD :'cdc_password';
CREATE DATABASE atlasflow_ops;
SQL

![image](https://github.com/user-attachments/assets/d9522161-6cff-4ce0-bd95-b8b39bc7d6f8)

5.	Creamos otro archivo donde vamos a inicializar todas las tablas y los datos, llamado 10-atlasflow-schema.sql y, también lo guardamos en la carpeta init.

Código:

          \connect atlasflow_ops
          
          CREATE TABLE public.customers (
              customer_id       VARCHAR(24) PRIMARY KEY,
              customer_name     VARCHAR(120) NOT NULL,
              customer_segment  VARCHAR(32) NOT NULL,
              country_code      CHAR(2) NOT NULL,
              created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
              updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
          );
          
          CREATE TABLE public.orders (
              order_id              VARCHAR(24) PRIMARY KEY,
              external_order_ref    VARCHAR(40) NOT NULL UNIQUE,
              customer_id           VARCHAR(24) NOT NULL REFERENCES public.customers(customer_id),
              status                VARCHAR(24) NOT NULL,
              product_sku           VARCHAR(40) NOT NULL,
              quantity              INTEGER NOT NULL CHECK (quantity > 0),
              order_value           NUMERIC(12,2) NOT NULL CHECK (order_value >= 0),
              currency              CHAR(3) NOT NULL,
              order_created_at      TIMESTAMPTZ NOT NULL,
              promised_delivery_at  TIMESTAMPTZ NOT NULL,
              destination_country   CHAR(2) NOT NULL,
              updated_at            TIMESTAMPTZ NOT NULL DEFAULT now()
          );
          CREATE INDEX idx_orders_customer ON public.orders(customer_id);
          
          CREATE TABLE public.inventory_balances (
              warehouse_id       VARCHAR(24) NOT NULL,
              warehouse_name     VARCHAR(120) NOT NULL,
              region             VARCHAR(32) NOT NULL,
              product_sku        VARCHAR(40) NOT NULL,
              on_hand_quantity   INTEGER NOT NULL CHECK (on_hand_quantity >= 0),
              reserved_quantity  INTEGER NOT NULL CHECK (reserved_quantity >= 0),
              damaged_quantity   INTEGER NOT NULL DEFAULT 0 CHECK (damaged_quantity >= 0),
              updated_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
              PRIMARY KEY (warehouse_id, product_sku),
              CHECK (reserved_quantity + damaged_quantity <= on_hand_quantity)
          );
          
          CREATE TABLE public.carriers (
              carrier_id    VARCHAR(24) PRIMARY KEY,
              carrier_name  VARCHAR(120) NOT NULL,
              service_level VARCHAR(32) NOT NULL,
              home_region   VARCHAR(32) NOT NULL,
              active        BOOLEAN NOT NULL DEFAULT TRUE,
              updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
          );
          
          CREATE TABLE public.shipments (
              shipment_id          VARCHAR(24) PRIMARY KEY,
              order_id             VARCHAR(24) NOT NULL REFERENCES public.orders(order_id),
              carrier_id           VARCHAR(24) NOT NULL REFERENCES public.carriers(carrier_id),
              origin_warehouse_id  VARCHAR(24) NOT NULL,
              status               VARCHAR(24) NOT NULL,
              planned_arrival_at   TIMESTAMPTZ,
              actual_delivery_at   TIMESTAMPTZ,
              source_version       INTEGER NOT NULL DEFAULT 1 CHECK (source_version > 0),
              updated_at           TIMESTAMPTZ NOT NULL DEFAULT now()
          );
          CREATE INDEX idx_shipments_order ON public.shipments(order_id);
          
          CREATE TABLE public.tracking_events (
              event_id       VARCHAR(48) PRIMARY KEY,
              shipment_id    VARCHAR(24) NOT NULL REFERENCES public.shipments(shipment_id),
              event_type     VARCHAR(40) NOT NULL,
              event_time     TIMESTAMPTZ NOT NULL,
              location       VARCHAR(120) NOT NULL,
              delay_minutes  INTEGER NOT NULL DEFAULT 0,
              source         VARCHAR(32) NOT NULL DEFAULT 'synthetic-generator'
          );
          CREATE INDEX idx_tracking_shipment_time ON public.tracking_events(shipment_id, event_time);
          
          CREATE TABLE public.disruptions (
              disruption_id          VARCHAR(48) PRIMARY KEY,
              shipment_id            VARCHAR(24) REFERENCES public.shipments(shipment_id),
              disruption_type        VARCHAR(48) NOT NULL,
              severity               VARCHAR(16) NOT NULL,
              location               VARCHAR(120) NOT NULL,
              started_at             TIMESTAMPTZ NOT NULL,
              expected_delay_minutes INTEGER NOT NULL DEFAULT 0,
              active                 BOOLEAN NOT NULL DEFAULT TRUE,
              description            TEXT NOT NULL
          );
          CREATE INDEX idx_disruptions_shipment_active ON public.disruptions(shipment_id, active);
          
          INSERT INTO public.customers (customer_id, customer_name, customer_segment, country_code) VALUES
          ('CUST-001', 'Northstar Retail Group', 'enterprise', 'US'),
          ('CUST-002', 'Rhine Valley Stores', 'enterprise', 'DE'),
          ('CUST-003', 'Merlion Supply Co', 'mid_market', 'SG'),
          ('CUST-004', 'Lowlands Market', 'mid_market', 'NL'),
          ('CUST-005', 'Southern Cross Retail', 'small_business', 'AU'),
          ('CUST-006', 'Maple Distribution', 'mid_market', 'CA');
          
          INSERT INTO public.orders (
              order_id, external_order_ref, customer_id, status, product_sku, quantity,
              order_value, currency, order_created_at, promised_delivery_at, destination_country
          ) VALUES
          ('ORD-001', 'EXT-10001', 'CUST-001', 'shipped',    'SKU-LAPTOP-A',   40, 35960.00, 'USD', now() - interval '4 days', now() + interval '2 days', 'US'),
          ('ORD-002', 'EXT-10002', 'CUST-002', 'shipped',    'SKU-DOCK-A',     80, 10320.00, 'EUR', now() - interval '6 days', now() + interval '1 day', 'DE'),
          ('ORD-003', 'EXT-10003', 'CUST-003', 'processing', 'SKU-MONITOR-A',  30,  7470.00, 'SGD', now() - interval '2 days', now() + interval '4 days', 'SG'),
          ('ORD-004', 'EXT-10004', 'CUST-004', 'delivered',  'SKU-LAPTOP-A',   25, 22475.00, 'EUR', now() - interval '9 days', now() - interval '2 days', 'NL'),
          ('ORD-005', 'EXT-10005', 'CUST-005', 'shipped',    'SKU-HEADSET-A',  50,  3950.00, 'AUD', now() - interval '5 days', now() - interval '1 day', 'AU'),
          ('ORD-006', 'EXT-10006', 'CUST-001', 'confirmed',  'SKU-KEYBOARD-A', 60,  3540.00, 'USD', now() - interval '1 day', now() + interval '5 days', 'US'),
          ('ORD-007', 'EXT-10007', 'CUST-006', 'processing', 'SKU-DOCK-A',     35,  4515.00, 'CAD', now() - interval '3 days', now() + interval '3 days', 'CA'),
          ('ORD-008', 'EXT-10008', 'CUST-002', 'shipped',    'SKU-LAPTOP-A',   35, 31465.00, 'EUR', now() - interval '3 days', now() + interval '1 day', 'DE');
          
          INSERT INTO public.inventory_balances (
              warehouse_id, warehouse_name, region, product_sku,
              on_hand_quantity, reserved_quantity, damaged_quantity
          ) VALUES
          ('WH-US-EAST', 'East Coast Distribution Center', 'NA-EAST', 'SKU-LAPTOP-A',   120, 85, 2),
          ('WH-US-EAST', 'East Coast Distribution Center', 'NA-EAST', 'SKU-KEYBOARD-A', 200, 145, 1),
          ('WH-US-EAST', 'East Coast Distribution Center', 'NA-EAST', 'SKU-DOCK-A',     150, 50, 0),
          ('WH-EU-WEST', 'Western Europe Distribution Center', 'EU-WEST', 'SKU-LAPTOP-A', 100, 20, 5),
          ('WH-EU-WEST', 'Western Europe Distribution Center', 'EU-WEST', 'SKU-DOCK-A',   160, 90, 4),
          ('WH-EU-WEST', 'Western Europe Distribution Center', 'EU-WEST', 'SKU-HEADSET-A', 90, 35, 10),
          ('WH-APAC-SG', 'Singapore Regional Distribution Center', 'APAC', 'SKU-MONITOR-A', 70, 42, 3),
          ('WH-APAC-SG', 'Singapore Regional Distribution Center', 'APAC', 'SKU-LAPTOP-A', 45, 20, 0);
          
          INSERT INTO public.carriers (carrier_id, carrier_name, service_level, home_region) VALUES
          ('CARR-001', 'Carrier Alpha', 'express', 'NA'),
          ('CARR-002', 'Carrier Beta', 'standard', 'EU'),
          ('CARR-003', 'Carrier Gamma', 'premium', 'GLOBAL'),
          ('CARR-004', 'Carrier Delta', 'economy', 'APAC');
          
          INSERT INTO public.shipments (
              shipment_id, order_id, carrier_id, origin_warehouse_id, status,
              planned_arrival_at, actual_delivery_at, source_version
          ) VALUES
          ('SHP-001', 'ORD-001', 'CARR-003', 'WH-US-EAST', 'in_transit', now() + interval '2 days', NULL, 1),
          ('SHP-002', 'ORD-002', 'CARR-002', 'WH-EU-WEST', 'delayed',    now() - interval '1 day', NULL, 2),
          ('SHP-003', 'ORD-003', 'CARR-004', 'WH-APAC-SG',  'booked',     now() + interval '4 days', NULL, 1),
          ('SHP-004', 'ORD-004', 'CARR-002', 'WH-EU-WEST',  'delivered',  now() - interval '2 days', now() - interval '2 days', 2),
          ('SHP-005', 'ORD-005', 'CARR-001', 'WH-EU-WEST',  'in_transit', now() - interval '1 day', NULL, 1),
          ('SHP-006', 'ORD-006', 'CARR-003', 'WH-US-EAST',  'planned',    now() + interval '5 days', NULL, 1),
          ('SHP-007', 'ORD-007', 'CARR-004', 'WH-EU-WEST',  'in_transit', now() + interval '3 days', NULL, 1),
          ('SHP-008', 'ORD-008', 'CARR-002', 'WH-EU-WEST',  'in_transit', now() + interval '1 day', NULL, 1);
          
          GRANT CONNECT ON DATABASE atlasflow_ops TO atlasflow_cdc;
          GRANT USAGE ON SCHEMA public TO atlasflow_cdc;
          GRANT SELECT ON ALL TABLES IN SCHEMA public TO atlasflow_cdc;
          ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO atlasflow_cdc;


![image](https://github.com/user-attachments/assets/6760a729-ea06-49a8-80fa-a571e44d6ef1)

Luego, en la terminal desde la carpeta raíz ejecutamos el siguiente comando.

Código:

        python -m venv .venv

esto creara el entorno virtual

![image](https://github.com/user-attachments/assets/22a7c575-a48d-4f2a-9c4a-b5a1a3b21cf0)

![image](https://github.com/user-attachments/assets/7603f916-ccfa-45b3-ae84-303c95c54017)

![image](https://github.com/user-attachments/assets/60356748-f97b-483f-badf-77a7208e40f4)

Ahora, activamos el entorno virtual.

Código:

      .venv\scripts\activate

![image](https://github.com/user-attachments/assets/ac5a943f-853e-4e85-8cfe-c4d020707c8a)

Instalación de requerimientos.

Código:

        pip install -r requirements.txt

![image](https://github.com/user-attachments/assets/a79c3024-8e18-4281-92eb-88e0eb77bfda)

Luego creamos un archivo .env.example en la carpeta raíz.

Powershell:

            New-Item -ItemType File -Name ".env.example"



Ahora, agregamos las variables al archivo  .env.example

Abre el archivo con bloc de notas y pega el siguiente código.

Código:

        # ==========================================
        # AtlasFlow Logistics - Variables de entorno locales
        # Uso: copiar a .env y reemplazar todos los valores "CHANGE_ME"
        # ==========================================
        
        # --- PostgreSQL (fuente / base de datos operacional) ---
        POSTGRES_USER=atlasflow_admin
        POSTGRES_PASSWORD=CHANGE_ME_postgres_password
        POSTGRES_DB=postgres
        POSTGRES_PORT=55432
        
        # --- CDC (Captura de cambios de PostgreSQL) ---
        # Se utiliza para la replicación lógica de Debezium/PostgreSQL
        CDC_PASSWORD=CHANGE_ME_cdc_password
        
        # --- Almacenamiento de objetos S3 compatible (RustFS) ---
        # También utilizado por Iceberg, Flink y Trino para acceder a S3
        RUSTFS_ACCESS_KEY=CHANGE_ME_rustfs_access_key
        RUSTFS_SECRET_KEY=CHANGE_ME_rustfs_secret_key
        
        # --- Superset ---
        SUPERSET_SECRET_KEY=CHANGE_ME_superset_secret_key
        SUPERSET_DB_PASSWORD=CHANGE_ME_superset_db_password
        SUPERSET_ADMIN_USERNAME=atlasadmin
        SUPERSET_ADMIN_PASSWORD=CHANGE_ME_superset_admin_password
        SUPERSET_ADMIN_EMAIL=atlasadmin@local.test
        
        # --- Grafana ---
        GRAFANA_ADMIN_USER=atlasadmin
        GRAFANA_ADMIN_PASSWORD=CHANGE_ME_grafana_admin_password

Luego, guarda el archivo.

Ahora, en el archivo .env  hacemos lo siguiente:

1.	Pegamos el mismo código de .env.example, pero tendremos que cambiar lo valores antes de guardarlo.

Powershell:

            Copy-Item .env.example .env

2.	Edita .env y reemplaza todos los CHANGE_ME_... con valores reales. Para las contraseñas puedes generarlas rápidamente con PowerShell:

Powershell:

            -join ((48..57) + (65..90) + (97..122) | Get-Random -Count 32 | ForEach-Object {[char]$_})


.env:

      # ==========================================
      # AtlasFlow Logistics - Variables de entorno locales
      # Uso: copiar a .env y reemplazar todos los valores "CHANGE_ME"
      # ==========================================
      
      # --- PostgreSQL (fuente / base de datos operacional) ---
      POSTGRES_USER=atlasflow_admin
      POSTGRES_PASSWORD=CHANGE_ME_postgres_password
      POSTGRES_DB=postgres
      POSTGRES_PORT=55432
      
      # --- CDC (Captura de cambios de PostgreSQL) ---
      # Se utiliza para la replicación lógica de Debezium/PostgreSQL
      CDC_PASSWORD=CHANGE_ME_cdc_password
      
      # --- Almacenamiento de objetos S3 compatible (RustFS) ---
      # También utilizado por Iceberg, Flink y Trino para acceder a S3
      RUSTFS_ACCESS_KEY=CHANGE_ME_rustfs_access_key
      RUSTFS_SECRET_KEY=CHANGE_ME_rustfs_secret_key
      
      # --- Superset ---
      SUPERSET_SECRET_KEY=CHANGE_ME_superset_secret_key
      SUPERSET_DB_PASSWORD=CHANGE_ME_superset_db_password
      SUPERSET_ADMIN_USERNAME=atlasadmin
      SUPERSET_ADMIN_PASSWORD=CHANGE_ME_superset_admin_password
      SUPERSET_ADMIN_EMAIL=atlasadmin@local.test
      
      # --- Grafana ---
      GRAFANA_ADMIN_USER=atlasadmin
      GRAFANA_ADMIN_PASSWORD=CHANGE_ME_grafana_admin_password

Luego de reemplazar todo, guarda el archivo.

Ejecutaremos ahora el siguiente código.

Código:

        Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

Esto permite ejecutar scripts de PowerShell solo en la sesión actual, sin cambiar la configuración permanente del sistema.

Luego ejecutamos el archivo prepare-local-env de la carpeta scripts.

Powreshell:

            .\scripts\prepare-local-env.ps1


![image](https://github.com/user-attachments/assets/867a7de7-437f-4598-9067-47a55fe6ee0b)

Ahora, levantaremos la infraestructura con docker compose.

Powershell:

            Docker compose up -d –build

![image](https://github.com/user-attachments/assets/4c250e12-0b91-4787-844d-4830ac4d1510)

![image](https://github.com/user-attachments/assets/d08c831f-7544-4231-b9b7-35ddde65d133)

Luego aplicamos un test.

Código:

        .\.venv\Scripts\python.exe .\scripts\smoke-test-atlasflow.py


Ahora, nos vamos a docker desktop y hacemos clic en el puerto 18080:8080 de trino

![image](https://github.com/user-attachments/assets/d3493710-19e8-4fa0-971e-0d969ea33d14)

Y se abrirá la siguiente ventana.

![image](https://github.com/user-attachments/assets/0a6eb39a-a7d0-4ebf-ba2d-2a4e1d890622)

Username: atlasadmin

Luego, veras la siguiente ventana.

![image](https://github.com/user-attachments/assets/1b0210f0-49bc-4367-9c6d-796e16621c0f)

También podemos ver el panel de Flink haciendo clic en el puerto 8081:8081 de flink jobmanager.

![image](https://github.com/user-attachments/assets/b14104d3-8675-4aa0-9889-08a6efbeafe9)

Ahora, revisamos la interface de usuario de grafana.

Hacemos clic en el puerto 3000:3000

![image](https://github.com/user-attachments/assets/0ce20cee-d43d-4256-a247-2cab92c40713)

![image](https://github.com/user-attachments/assets/8b8c069f-b1d8-4b05-be6f-077ab01708c0)

Username: atlasadmin

Das clic en ingresar y al abrirse la ventana de grafana, haces clic en dashboard y por último, haces clic en AtlasFlow-Plataform_Observability.

![image](https://github.com/user-attachments/assets/d4febe77-0b36-4631-abcc-6735775ece7f)

Y podrás ver la siguiente ventana.

![image](https://github.com/user-attachments/assets/be118bbf-b291-4a74-8194-be0f8cf33e53)

Luego, verificamos Kafka, para ello hacemos clic en el puerto 8090:8080 y se abrirá automáticamente.

![image](https://github.com/user-attachments/assets/3ab41e72-2e51-4a80-9d9f-bc3afcdb46fa)

Luego, abrimos la interface de usuario de Superset haciendo clic en el puerto 8088:8088

![image](https://github.com/user-attachments/assets/4b065954-a0bd-4f44-891b-41493ef2ef9a)

Username: atlasadmin

Password: xxxxxxxx  el que hayas registrado en el archivo .env

Ejemplo:

![image](https://github.com/user-attachments/assets/96428173-210b-4420-92b6-497967db8eaf)

![image](https://github.com/user-attachments/assets/e7c071d1-3945-487b-97fa-81fee389d6c0)

Mas adelante crearemos los dashboards.

Ahora, revisamos prometheus, hacemos clic en el puerto 9090:9090

![image](https://github.com/user-attachments/assets/5c2f0688-d453-4cf7-89e7-800b1cb5974a)


![image](https://github.com/user-attachments/assets/68cf53c2-500b-4f0b-a71f-4b0200ad3bb0)

Ahora, dentro de la carpeta runtime creamos un archivo llamado .gitkeep


![image](https://github.com/user-attachments/assets/df5671c7-08ef-4568-a904-bbb3d5057654)

El archivo .gitkeep sirve para incluir y conservar carpetas vacías dentro de un repositorio de Git, ya que Git por sí solo no rastrea directorios sin archivos.

Bueno como ya terminamos con el tema de infraestructura, ahora pasaremos a ver el tema de transmisión.

Primero, en powershell en la carpeta raíz creamos el entorno virtual.

Powershell:

            .venv\scripts\activate

Segundo, ejecutamos lo siguiente:

Powershell:

            Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

Esto permite ejecutar scripts de PowerShell solo en la sesión actual, sin cambiar la configuración permanente del sistema.

Luego ejecutamos los tópicos de la carpeta scripts.

Powreshell:

            .\scripts\create-connect-topics.ps1

![image](https://github.com/user-attachments/assets/94539a7a-d96a-4331-8102-691dda8decdc)

Ahora, crearemos una nueva carpeta para los conectores del proyecto.

Powershell:

mkdir connectors

![image](https://github.com/user-attachments/assets/56107653-6581-474f-97a0-3fa8d01b67d0)

Verificamos la creación.

![image](https://github.com/user-attachments/assets/2189e3e2-21d9-4e1c-9cbb-9b71aeee8c38)

Luego dentro de connectors creamos un archivo llamado postgres-cdc-connector.json

Powershell:

            cd connectors

Ahora, entramos a VSCode y, dentro de la carpeta connectors, creamos un archivo llamado postgres-cdc-connector.json

código:

        {
          "name": "atlasflow-postgres-cdc",
          "config": {
            "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
            "tasks.max": "1",
            "database.hostname": "postgres",
            "database.port": "5432",
            "database.user": "atlasflow_cdc",
            "database.password": "__CDC_PASSWORD__",
            "database.dbname": "atlasflow_ops",
            "topic.prefix": "atlasflow",
            "plugin.name": "pgoutput",
            "slot.name": "atlasflow_ops_slot",
            "publication.name": "atlasflow_publication",
            "publication.autocreate.mode": "disabled",
            "schema.include.list": "public",
            "table.include.list": "public.customers,public.orders,public.inventory_balances,public.carriers,public.shipments,public.tracking_events,public.disruptions",
            "snapshot.mode": "initial",
            "tombstones.on.delete": "false",
            "decimal.handling.mode": "string",
            "transforms": "route",
            "transforms.route.type": "org.apache.kafka.connect.transforms.RegexRouter",
            "transforms.route.regex": "atlasflow\\.public\\..*",
            "transforms.route.replacement": "atlasflow.cdc.v1"
          }
        }


Y guardamos.

![image](https://github.com/user-attachments/assets/281dd3e7-72f5-497a-99db-cf534ab11ad2)

Ejecutaremos ahora el archivo setup-cdc-publications de la carpeta scripts, para crear o validar la publicación de PostgreSQL.

El esquema y los datos iniciales se crean automáticamente cuando se inicializa por primera vez el volumen de datos de PostgreSQL.

Powershell:

            .\scripts\setup-cdc-publications.ps1

![image](https://github.com/user-attachments/assets/da81acfe-9c0d-4e26-927e-67393747daa9)

Debezium utiliza esta publicación para capturar los cambios de las siete tablas operativas.

Ahora, registramos el conector Debezium.

Powershell:

          .\scripts\register-debezium-connectors.ps1

![image](https://github.com/user-attachments/assets/5d3533d7-0bcf-49d3-85f8-a457e375cad4)

Verificaremos en la interface de usuario de Kafka que aparezca el topics 

![image](https://github.com/user-attachments/assets/abce1b75-1a6d-46c1-9d58-7cf1addb337a)

![image](https://github.com/user-attachments/assets/7585ac7d-6be7-4fca-8701-b647562f8326)

![image](https://github.com/user-attachments/assets/bf3298ff-ba25-4749-a6ea-9bbd588936e6)

Ahora, en la carpeta sql/bronce crearé una plantilla llamada Bootstrap_bronze_tables.sql.template

![image](https://github.com/user-attachments/assets/82ddad1a-645b-424b-a0b1-eae48e363399)

Código:

        SET 'execution.runtime-mode' = 'streaming';
        CREATE CATALOG atlasflow WITH (
          'type' = 'iceberg', 'catalog-impl' = 'org.apache.iceberg.rest.RESTCatalog',
          'uri' = 'http://iceberg-rest:8181', 'warehouse' = 's3://warehouse/',
          'io-impl' = 'org.apache.iceberg.aws.s3.S3FileIO',
          's3.endpoint' = 'http://object-store:9000',
          's3.access-key-id' = '__RUSTFS_ACCESS_KEY__',
          's3.secret-access-key' = '__RUSTFS_SECRET_KEY__', 's3.path-style-access' = 'true'
        );
        CREATE DATABASE IF NOT EXISTS atlasflow.bronze;
        CREATE TABLE IF NOT EXISTS atlasflow.bronze.cdc_events (
          kafka_key STRING, raw_payload STRING, topic_name STRING,
          partition_id INT, offset_value BIGINT,
          kafka_timestamp TIMESTAMP_LTZ(3), ingested_at TIMESTAMP_LTZ(3)
        ) WITH ('format-version' = '2', 'write.format.default' = 'parquet');

Luego, creamos un archivo más llamado 01_cdc_to_bronze.sql.template

![image](https://github.com/user-attachments/assets/9e14ba25-5330-4ca1-bf39-f0a75873133d)

Código:

        SET 'execution.runtime-mode' = 'streaming';
        SET 'execution.checkpointing.interval' = '10s';
        SET 'execution.checkpointing.mode' = 'EXACTLY_ONCE';
        SET 'execution.checkpointing.timeout' = '60s';
        SET 'execution.checkpointing.tolerable-failed-checkpoints' = '3';
        SET 'state.checkpoints.dir' = 'file:///opt/flink/checkpoints';
        SET 'state.savepoints.dir' = 'file:///opt/flink/savepoints';
        SET 'pipeline.name' = 'atlasflow-bronze-cdc';
        
        CREATE CATALOG atlasflow WITH (
          'type' = 'iceberg', 'catalog-impl' = 'org.apache.iceberg.rest.RESTCatalog',
          'uri' = 'http://iceberg-rest:8181', 'warehouse' = 's3://warehouse/',
          'io-impl' = 'org.apache.iceberg.aws.s3.S3FileIO',
          's3.endpoint' = 'http://object-store:9000',
          's3.access-key-id' = '__RUSTFS_ACCESS_KEY__',
          's3.secret-access-key' = '__RUSTFS_SECRET_KEY__', 's3.path-style-access' = 'true'
        );
        
        CREATE TEMPORARY TABLE kafka_cdc_source (
          kafka_key STRING, raw_payload STRING,
          topic_name STRING METADATA FROM 'topic' VIRTUAL,
          partition_id INT METADATA FROM 'partition' VIRTUAL,
          offset_value BIGINT METADATA FROM 'offset' VIRTUAL,
          kafka_timestamp TIMESTAMP_LTZ(3) METADATA FROM 'timestamp' VIRTUAL,
          ingested_at AS PROCTIME()
        ) WITH (
          'connector' = 'kafka', 'topic' = 'atlasflow.cdc.v1',
          'properties.bootstrap.servers' = 'kafka:19092',
          'properties.group.id' = 'atlasflow-bronze-v1',
          'scan.startup.mode' = 'earliest-offset',
          'key.format' = 'raw', 'key.fields' = 'kafka_key', 'key.raw.charset' = 'UTF-8',
          'value.format' = 'raw', 'value.raw.charset' = 'UTF-8', 'value.fields-include' = 'EXCEPT_KEY'
        );
        
        INSERT INTO atlasflow.bronze.cdc_events
          (kafka_key, raw_payload, topic_name, partition_id, offset_value, kafka_timestamp, ingested_at)
        SELECT kafka_key, raw_payload, topic_name, partition_id, offset_value, kafka_timestamp, ingested_at
        FROM kafka_cdc_source;


Y guardamos el archivo.

______________________________________________________________________________________________________________________________________________________________________________________________

### Start Bronze and Register Debezium

Iniciamos primero el trabajo de transmisión de Bronze Flink.

Powershell:

            .\scripts\submit-streaming-stage.ps1 -Stage Bronze

![image](https://github.com/user-attachments/assets/9398a416-2114-4833-bbbd-8b7ec733e871)

Abrimos la interface de usuario de Flink para verificar que todo va bien.

![image](https://github.com/user-attachments/assets/17c012a0-0e41-4526-a09a-bf1bc0d0be15)

![image](https://github.com/user-attachments/assets/bfd3c99a-870a-4797-9843-4992b8de2951)

Podemos ver atlasflow-bronze -cdc está ejecutándose.

Luego, ejecutamos el siguiente código.

Powershell:

          .\.venv\Scripts\python.exe .\scripts\wait-for-cdc-snapshot.py --table atlasflow.bronze.cdc_events --minimum-rows 34 --timeout 60


Este script bloquea la terminal hasta que Debezium termine de cargar el snapshot inicial de PostgreSQL en la tabla Bronze de Iceberg.

Desglose breve:

| Parte | Significado |
|-------|-------------|
| .\.venv\Scripts\python.exe | Usa el Python del entorno virtual del proyecto |
| .\scripts\wait-for-cdc-snapshot.py | Script que hace consultas periódicas a Trino/Iceberg |
| --table atlasflow.bronze.cdc_events | La tabla Bronze donde llegan los eventos CDC |
| --minimum-rows 34 | Espera hasta que haya ≥ 34 filas (el tamaño del snapshot) |
| --timeout 60 | Si en 60 segundos no llega, falla con error| 

**¿Por qué existe?**

Cuando registras el conector Debezium, este hace dos cosas:

1.	📸 Snapshot inicial: copia toda la tabla de PostgreSQL de una vez.

2.	🔄 Streaming: captura cambios en vivo (INSERT/UPDATE/DELETE).

El snapshot tarda unos segundos en viajar por Kafka → Flink → Iceberg. Si ejecutas el smoke-test antes de que termine, verás FAIL | Gold table query o FAIL | Flink jobs.
Este script cierra esa brecha temporal: se queda "mirando" la tabla cada pocos segundos y solo devuelve el control cuando ya tiene los 34 eventos esperados (o falla si tarda más de 60s).

![image](https://github.com/user-attachments/assets/b8a22edf-f80c-4a84-8ff1-5c0564c4f604)

___________________________________________________________________________________________________________________________________________________________________________________________________

### Silver layer

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()

![image]()
