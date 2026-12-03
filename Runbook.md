![image](https://github.com/user-attachments/assets/315d6c12-62ba-43bf-8806-8a2d676dc154)

1.	Creamos una carpeta, la cual llamaremos Atlas_Flow_Logistics
2.	Descarga del repositorio https://github.com/AllGoHer/Real-Time-Supply-Chain los siguientes archivos.


![image](https://github.com/user-attachments/assets/ea00140c-e5ea-48b0-91eb-8184793788b9)

3.	Dentro de la carpeta Atlas_Flow_Logisctics crea la carpeta docker y, dentro de la carpeta docker crea la carpeta postgres y, dentro de postgres crea la carpeta init.


![image](https://github.com/user-attachments/assets/3ef96581-6efe-4dd1-b043-272076848527)

4.	Abrimos VSCode y creamos el archivo 00-atlasflow-bootstrap y lo guardamos en la carpeta init que creamos en el paso anterior. Antes de guardar la carpeta, poner al final del nombre .sh

![image](https://github.com/user-attachments/assets/5a8495e7-05cd-4a5c-9881-9c3005186897)

<br><br>

![image](https://github.com/user-attachments/assets/b4a37276-a583-4b95-bf23-081617ca6705)

<br><br>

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

<br><br>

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

<br><br>

![image](https://github.com/user-attachments/assets/7603f916-ccfa-45b3-ae84-303c95c54017)

<br><br>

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

<br><br>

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

<br><br>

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

<br><br>

![image](https://github.com/user-attachments/assets/e7c071d1-3945-487b-97fa-81fee389d6c0)

Mas adelante crearemos los dashboards.

Ahora, revisamos prometheus, hacemos clic en el puerto 9090:9090

![image](https://github.com/user-attachments/assets/5c2f0688-d453-4cf7-89e7-800b1cb5974a)

<br><br>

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

<br><br>

![image](https://github.com/user-attachments/assets/7585ac7d-6be7-4fca-8701-b647562f8326)

<br><br>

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

<br><br>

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

Creamos el archivo llamado Bootstrap_silver_tables.sql.template en la carpeta sql/silver 

Código:

        T 'execution.runtime-mode' = 'streaming';
        CREATE CATALOG atlasflow WITH (
          'type' = 'iceberg', 'catalog-impl' = 'org.apache.iceberg.rest.RESTCatalog',
          'uri' = 'http://iceberg-rest:8181', 'warehouse' = 's3://warehouse/',
          'io-impl' = 'org.apache.iceberg.aws.s3.S3FileIO',
          's3.endpoint' = 'http://object-store:9000',
          's3.access-key-id' = '__RUSTFS_ACCESS_KEY__',
          's3.secret-access-key' = '__RUSTFS_SECRET_KEY__', 's3.path-style-access' = 'true'
        );
        CREATE DATABASE IF NOT EXISTS atlasflow.silver;
        CREATE TABLE IF NOT EXISTS atlasflow.silver.cdc_changes (
          source_table STRING, operation STRING, entity_id STRING, event_time TIMESTAMP_LTZ(3),
          customer_id STRING, customer_name STRING, customer_segment STRING, customer_country STRING,
          order_id STRING, external_order_ref STRING, order_customer_id STRING, order_status STRING,
          product_sku STRING, order_quantity INT, order_value STRING, currency STRING,
          order_created_at STRING, promised_delivery_at STRING, destination_country STRING,
          warehouse_id STRING, warehouse_name STRING, region STRING,
          on_hand_quantity INT, reserved_quantity INT, damaged_quantity INT,
          carrier_id STRING, carrier_name STRING, service_level STRING, home_region STRING,
          shipment_id STRING, shipment_order_id STRING, shipment_carrier_id STRING,
          origin_warehouse_id STRING, shipment_status STRING, planned_arrival_at STRING, actual_delivery_at STRING,
          tracking_event_id STRING, tracking_shipment_id STRING, tracking_event_type STRING,
          tracking_event_time STRING, tracking_location STRING, tracking_delay_minutes INT,
          disruption_id STRING, disruption_shipment_id STRING, disruption_type STRING,
          disruption_severity STRING, disruption_location STRING, disruption_started_at STRING,
          disruption_expected_delay_minutes INT, disruption_active STRING,
          quality_status STRING, kafka_topic STRING, kafka_partition INT, kafka_offset BIGINT,
          raw_payload STRING, ingested_at TIMESTAMP_LTZ(3)
        ) WITH ('format-version' = '2', 'write.format.default' = 'parquet');


![image](https://github.com/user-attachments/assets/d356db81-ba52-4c72-9234-cc3213646d28)

Y luego, el archivo 01_cdc_to_silver.sql.template.

Código:

        SET 'execution.runtime-mode' = 'streaming';
        SET 'execution.checkpointing.interval' = '10s';
        SET 'execution.checkpointing.mode' = 'EXACTLY_ONCE';
        SET 'execution.checkpointing.timeout' = '60s';
        SET 'execution.checkpointing.tolerable-failed-checkpoints' = '3';
        SET 'state.checkpoints.dir' = 'file:///opt/flink/checkpoints';
        SET 'state.savepoints.dir' = 'file:///opt/flink/savepoints';
        SET 'table.local-time-zone' = 'UTC';
        SET 'table.dynamic-table-options.enabled' = 'true';
        SET 'pipeline.name' = 'atlasflow-silver-cdc-normalize';
        CREATE CATALOG atlasflow WITH (
          'type' = 'iceberg', 'catalog-impl' = 'org.apache.iceberg.rest.RESTCatalog',
          'uri' = 'http://iceberg-rest:8181', 'warehouse' = 's3://warehouse/',
          'io-impl' = 'org.apache.iceberg.aws.s3.S3FileIO',
          's3.endpoint' = 'http://object-store:9000',
          's3.access-key-id' = '__RUSTFS_ACCESS_KEY__',
          's3.secret-access-key' = '__RUSTFS_SECRET_KEY__', 's3.path-style-access' = 'true'
        );
        
        CREATE TEMPORARY TABLE bronze_source (
          kafka_key STRING, raw_payload STRING, topic_name STRING, partition_id INT,
          offset_value BIGINT, kafka_timestamp TIMESTAMP_LTZ(3), ingested_at TIMESTAMP_LTZ(3)
        ) WITH (
          'connector' = 'iceberg', 'catalog-name' = 'atlasflow', 'catalog-type' = 'rest',
          'catalog-database' = 'bronze', 'catalog-table' = 'cdc_events',
          'uri' = 'http://iceberg-rest:8181', 'warehouse' = 's3://warehouse/',
          'io-impl' = 'org.apache.iceberg.aws.s3.S3FileIO',
          's3.endpoint' = 'http://object-store:9000',
          's3.access-key-id' = '__RUSTFS_ACCESS_KEY__',
          's3.secret-access-key' = '__RUSTFS_SECRET_KEY__', 's3.path-style-access' = 'true',
          'streaming' = 'true', 'starting-strategy' = 'TABLE_SCAN_THEN_INCREMENTAL', 'monitor-interval' = '5s'
        );
        
        INSERT INTO atlasflow.silver.cdc_changes
        SELECT
          source_table, operation, entity_id,
          TO_TIMESTAMP_LTZ(TRY_CAST(JSON_VALUE(event_json, '$.ts_ms' NULL ON EMPTY NULL ON ERROR) AS BIGINT), 3),
          JSON_VALUE(event_json, '$.after.customer_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.customer_name' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.customer_segment' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.country_code' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.order_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.external_order_ref' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.customer_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.status' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.product_sku' NULL ON EMPTY NULL ON ERROR),
          TRY_CAST(JSON_VALUE(event_json, '$.after.quantity' NULL ON EMPTY NULL ON ERROR) AS INT),
          JSON_VALUE(event_json, '$.after.order_value' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.currency' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.order_created_at' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.promised_delivery_at' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.destination_country' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.warehouse_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.warehouse_name' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.region' NULL ON EMPTY NULL ON ERROR),
          TRY_CAST(JSON_VALUE(event_json, '$.after.on_hand_quantity' NULL ON EMPTY NULL ON ERROR) AS INT),
          TRY_CAST(JSON_VALUE(event_json, '$.after.reserved_quantity' NULL ON EMPTY NULL ON ERROR) AS INT),
          TRY_CAST(JSON_VALUE(event_json, '$.after.damaged_quantity' NULL ON EMPTY NULL ON ERROR) AS INT),
          JSON_VALUE(event_json, '$.after.carrier_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.carrier_name' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.service_level' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.home_region' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.shipment_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.order_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.carrier_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.origin_warehouse_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.status' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.planned_arrival_at' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.actual_delivery_at' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.event_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.shipment_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.event_type' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.event_time' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.location' NULL ON EMPTY NULL ON ERROR),
          TRY_CAST(JSON_VALUE(event_json, '$.after.delay_minutes' NULL ON EMPTY NULL ON ERROR) AS INT),
          JSON_VALUE(event_json, '$.after.disruption_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.shipment_id' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.disruption_type' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.severity' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.location' NULL ON EMPTY NULL ON ERROR),
          JSON_VALUE(event_json, '$.after.started_at' NULL ON EMPTY NULL ON ERROR),
          TRY_CAST(JSON_VALUE(event_json, '$.after.expected_delay_minutes' NULL ON EMPTY NULL ON ERROR) AS INT),
          JSON_VALUE(event_json, '$.after.active' NULL ON EMPTY NULL ON ERROR),
          CASE
            WHEN raw_payload IS JSON OBJECT
             AND source_table IN ('customers', 'orders', 'inventory_balances', 'carriers', 'shipments', 'tracking_events', 'disruptions')
             AND operation IN ('c', 'r', 'u', 'd') THEN 'VALID'
            ELSE 'INVALID'
          END,
          topic_name, partition_id, offset_value, raw_payload, ingested_at
        FROM (
          SELECT *,
            JSON_VALUE(event_json, '$.source.table' NULL ON EMPTY NULL ON ERROR) AS source_table,
            JSON_VALUE(event_json, '$.op' NULL ON EMPTY NULL ON ERROR) AS operation,
            CASE JSON_VALUE(event_json, '$.source.table' NULL ON EMPTY NULL ON ERROR)
              WHEN 'customers' THEN COALESCE(JSON_VALUE(event_json, '$.after.customer_id' NULL ON EMPTY NULL ON ERROR), JSON_VALUE(event_json, '$.before.customer_id' NULL ON EMPTY NULL ON ERROR))
              WHEN 'orders' THEN COALESCE(JSON_VALUE(event_json, '$.after.order_id' NULL ON EMPTY NULL ON ERROR), JSON_VALUE(event_json, '$.before.order_id' NULL ON EMPTY NULL ON ERROR))
              WHEN 'inventory_balances' THEN CONCAT(COALESCE(JSON_VALUE(event_json, '$.after.warehouse_id' NULL ON EMPTY NULL ON ERROR), JSON_VALUE(event_json, '$.before.warehouse_id' NULL ON EMPTY NULL ON ERROR)), '|', COALESCE(JSON_VALUE(event_json, '$.after.product_sku' NULL ON EMPTY NULL ON ERROR), JSON_VALUE(event_json, '$.before.product_sku' NULL ON EMPTY NULL ON ERROR)))
              WHEN 'carriers' THEN COALESCE(JSON_VALUE(event_json, '$.after.carrier_id' NULL ON EMPTY NULL ON ERROR), JSON_VALUE(event_json, '$.before.carrier_id' NULL ON EMPTY NULL ON ERROR))
              WHEN 'shipments' THEN COALESCE(JSON_VALUE(event_json, '$.after.shipment_id' NULL ON EMPTY NULL ON ERROR), JSON_VALUE(event_json, '$.before.shipment_id' NULL ON EMPTY NULL ON ERROR))
              WHEN 'tracking_events' THEN COALESCE(JSON_VALUE(event_json, '$.after.event_id' NULL ON EMPTY NULL ON ERROR), JSON_VALUE(event_json, '$.before.event_id' NULL ON EMPTY NULL ON ERROR))
              WHEN 'disruptions' THEN COALESCE(JSON_VALUE(event_json, '$.after.disruption_id' NULL ON EMPTY NULL ON ERROR), JSON_VALUE(event_json, '$.before.disruption_id' NULL ON EMPTY NULL ON ERROR))
              ELSE NULL
            END AS entity_id
          FROM (
            SELECT *,
              COALESCE(JSON_QUERY(raw_payload, '$.payload' NULL ON EMPTY NULL ON ERROR), raw_payload) AS event_json
            FROM bronze_source
          ) payload_source
        ) normalized;

![image](https://github.com/user-attachments/assets/ff0a1178-a6e4-4937-9c42-936d249fb9e0)

* **Normalización de Silver CDC**

Inicializar el trabajo de transmisión de Silver.

Powershell:

          .\scripts\submit-streaming-stage.ps1 -Stage Silver

![image](https://github.com/user-attachments/assets/ec194d5b-309b-4326-abcf-d2d991209fd4)

Ahora, en la interface de usuario de flink deberíamos ver ejecutándose atlasflow-silver-cdc-noramlize.

![image](https://github.com/user-attachments/assets/2c238b29-39ab-4747-95c9-2bc911f6c824)

Ahora, verificaremos que funcione correctamente.

Powershell:

            .\.venv\Scripts\python.exe .\scripts\wait-for-cdc-snapshot.py --table atlasflow.silver.cdc_changes --minimum-rows 34 --timeout 60


![image](https://github.com/user-attachments/assets/e1ea5bdb-d92e-409a-bbb8-782a0e60b2dd)

En la carpeta raíz, creamos la carpeta generators y, dentro de esta, creamos el archivo generate_logistics_data.py

Código:

        #!/usr/bin/env python3
        """Generate coherent logistics changes in PostgreSQL for the AtlasFlow demo.
        
        All writes stay in PostgreSQL. Debezium captures the existing seven-table
        schema and publishes the same CDC record shape used by the rest of the pipeline.
        """
        from __future__ import annotations
        
        import argparse
        import os
        import random
        import time
        import uuid
        from datetime import datetime, timezone
        from pathlib import Path
        from typing import Any
        
        import psycopg
        
        ROOT = Path(__file__).resolve().parents[1]
        FAULT_SHIPMENT = "SHP-008"
        LOCATIONS_BY_WAREHOUSE = {
            "WH-US-EAST": ["East Coast Hub", "Regional Delivery Center"],
            "WH-EU-WEST": ["Port of Rotterdam", "Regional Delivery Center"],
            "WH-APAC-SG": ["Singapore Gateway", "Regional Delivery Center"],
        }
        FALLBACK_LOCATIONS = [
            "East Coast Hub",
            "Port of Rotterdam",
            "Singapore Gateway",
            "Regional Delivery Center",
        ]
        DEMO_DISRUPTION_ID = "DSP-DEMO-SHP-008"
        DEMO_DISRUPTION_DESCRIPTION = "Synthetic port congestion scenario for the control-tower demo"
        
        # Keep these quantities mirrored in docker/postgres/init/10-atlasflow-schema.sql.
        # They intentionally demonstrate inventory risk in all three warehouse regions.
        INVENTORY_TARGETS = (
            ("WH-US-EAST", "SKU-LAPTOP-A", 120, 85, 2),   # ATP 33; SHP-001 needs 40
            ("WH-US-EAST", "SKU-KEYBOARD-A", 200, 145, 1),  # ATP 54; SHP-006 needs 60
            ("WH-EU-WEST", "SKU-LAPTOP-A", 100, 20, 5),  # ATP 75; covers delivered SHP-004 and SHP-008
            ("WH-EU-WEST", "SKU-DOCK-A", 160, 90, 4),   # ATP 66; SHP-002 needs 80
            ("WH-EU-WEST", "SKU-HEADSET-A", 90, 35, 10), # ATP 45; SHP-005 needs 50
            ("WH-APAC-SG", "SKU-MONITOR-A", 70, 42, 3),  # ATP 25; SHP-003 needs 30
        )
        
        
        def load_dotenv() -> None:
            """Load simple KEY=VALUE settings without needing a separate dotenv package."""
            env_file = ROOT / ".env"
            if not env_file.exists():
                raise FileNotFoundError(
                    ".env is missing. Copy .env.example to .env and set the required local development values first."
                )
            for line in env_file.read_text(encoding="utf-8").splitlines():
                line = line.strip()
                if not line or line.startswith("#") or "=" not in line:
                    continue
                key, value = line.split("=", 1)
                os.environ.setdefault(key.strip(), value.strip().strip('"').strip("'"))
        
        
        def connect() -> psycopg.Connection:
            load_dotenv()
            return psycopg.connect(
                host="localhost",
                port=int(os.environ.get("POSTGRES_PORT", "55432")),
                dbname="atlasflow_ops",
                user=os.environ.get("POSTGRES_USER", "atlasflow_admin"),
                password=os.environ["POSTGRES_PASSWORD"],
                connect_timeout=10,
            )
        
        
        def event_id(prefix: str) -> str:
            return f"{prefix}-{uuid.uuid4().hex[:16].upper()}"
        
        
        def ensure_demo_inventory(cursor: psycopg.Cursor[Any]) -> int:
            """Align seeded inventory values even when an existing Docker volume is reused.
        
            This changes source values only; it does not add or alter columns or tables.
            No update is emitted when a row already has the target quantities.
            """
            updated_rows = 0
            for warehouse_id, sku, on_hand, reserved, damaged in INVENTORY_TARGETS:
                cursor.execute(
                    "SELECT 1 FROM public.inventory_balances WHERE warehouse_id = %s AND product_sku = %s",
                    (warehouse_id, sku),
                )
                if cursor.fetchone() is None:
                    raise RuntimeError(
                        f"Expected inventory seed row not found: {warehouse_id}/{sku}. "
                        "Initialize the seven-table PostgreSQL seed data first."
                    )
                cursor.execute(
                    """UPDATE public.inventory_balances
                       SET on_hand_quantity = %s,
                           reserved_quantity = %s,
                           damaged_quantity = %s,
                           updated_at = now()
                       WHERE warehouse_id = %s AND product_sku = %s
                         AND (on_hand_quantity IS DISTINCT FROM %s
                           OR reserved_quantity IS DISTINCT FROM %s
                           OR damaged_quantity IS DISTINCT FROM %s)""",
                    (
                        on_hand, reserved, damaged, warehouse_id, sku,
                        on_hand, reserved, damaged,
                    ),
                )
                updated_rows += cursor.rowcount
            return updated_rows
        
        
        def load_shipments(cursor: psycopg.Cursor[Any]) -> list[dict[str, str]]:
            cursor.execute(
                """SELECT s.shipment_id, s.status, s.origin_warehouse_id,
                          CASE
                            WHEN inv.warehouse_id IS NOT NULL
                             AND (inv.on_hand_quantity - inv.reserved_quantity - inv.damaged_quantity) < o.quantity
                            THEN TRUE ELSE FALSE
                          END AS has_inventory_shortage
                   FROM public.shipments AS s
                   JOIN public.orders AS o ON o.order_id = s.order_id
                   LEFT JOIN public.inventory_balances AS inv
                     ON inv.warehouse_id = s.origin_warehouse_id
                    AND inv.product_sku = o.product_sku
                   ORDER BY s.shipment_id"""
            )
            rows = cursor.fetchall()
            if not rows:
                raise RuntimeError("No seeded shipments were found in public.shipments.")
            return [
                {
                    "shipment_id": row[0],
                    "status": row[1],
                    "origin_warehouse_id": row[2],
                    "has_inventory_shortage": bool(row[3]),
                }
                for row in rows
            ]
        
        
        def choose_event_type(
            shipment_id: str, status: str, has_inventory_shortage: bool, rng: random.Random
        ) -> str:
            """Choose an event compatible with the shipment's current state.
        
            Delivered shipments remain delivered; delayed shipments continue to report
            delays; ordinary shipments may progress, become delayed, or be delivered.
            SHP-008 is kept non-terminal so the fault-bundle scenario remains reusable.
            """
            current = (status or "").strip().lower()
            if current == "delivered":
                return "delivered"
            if current in {"delayed", "exception"}:
                return "delay"
            if shipment_id == FAULT_SHIPMENT:
                return rng.choices(["in_transit", "arrived_facility", "delay"], weights=[5, 3, 2])[0]
            # Do not generate a delivered event for a shipment that Gold currently flags
            # for a stock shortfall; that would make a completed shipment look actionable.
            if has_inventory_shortage:
                if current in {"planned", "booked", "confirmed"}:
                    return rng.choices(
                        ["picked_up", "in_transit", "arrived_facility", "delay"],
                        weights=[3, 3, 2, 2],
                    )[0]
                return rng.choices(
                    ["in_transit", "arrived_facility", "delay"], weights=[4, 3, 2]
                )[0]
            if current in {"planned", "booked", "confirmed"}:
                return rng.choices(
                    ["picked_up", "in_transit", "arrived_facility", "delay", "delivered"],
                    weights=[3, 3, 2, 2, 1],
                )[0]
            return rng.choices(
                ["in_transit", "arrived_facility", "delay", "delivered"],
                weights=[4, 3, 2, 1],
            )[0]
        
        
        def status_for_event(event_type: str) -> str:
            """Translate the latest tracking event into the compatible shipment state."""
            if event_type == "delay":
                return "delayed"
            if event_type == "delivered":
                return "delivered"
            # picked_up, in_transit and arrived_facility are all active transit states.
            return "in_transit"
        
        
        def synchronize_shipment_status(cursor: psycopg.Cursor[Any], shipment_id: str, event_type: str) -> str:
            """Keep shipment state and the newest generated tracking event coherent."""
            new_status = status_for_event(event_type)
            cursor.execute(
                """UPDATE public.shipments
                   SET status = %s,
                       actual_delivery_at = CASE
                           WHEN %s = 'delivered' THEN COALESCE(actual_delivery_at, now())
                           ELSE NULL
                       END,
                       source_version = source_version + 1,
                       updated_at = now()
                   WHERE shipment_id = %s
                     AND (status IS DISTINCT FROM %s
                       OR (%s = 'delivered' AND actual_delivery_at IS NULL)
                       OR (%s <> 'delivered' AND actual_delivery_at IS NOT NULL))""",
                (new_status, new_status, shipment_id, new_status, new_status, new_status),
            )
            if cursor.rowcount not in (0, 1):
                raise RuntimeError(f"Unexpected update count while synchronizing {shipment_id}: {cursor.rowcount}")
            return new_status
        
        
        def insert_tracking(
            cursor: psycopg.Cursor[Any],
            shipment_id: str,
            event_type: str,
            location: str,
            delay_minutes: int = 0,
        ) -> None:
            cursor.execute(
                """INSERT INTO public.tracking_events
                   (event_id, shipment_id, event_type, event_time, location, delay_minutes)
                   VALUES (%s, %s, %s, %s, %s, %s)""",
                (event_id("TRK"), shipment_id, event_type, datetime.now(timezone.utc), location, delay_minutes),
            )
        
        
        def run_baseline(cursor: psycopg.Cursor[Any], count: int, rng: random.Random) -> int:
            """Create ordinary tracking updates spread across all existing shipments."""
            shipments = load_shipments(cursor)
            for index in range(count):
                shipment = shipments[index % len(shipments)]
                shipment_id = shipment["shipment_id"]
                event_type = choose_event_type(
                    shipment_id,
                    shipment["status"],
                    shipment["has_inventory_shortage"],
                    rng,
                )
                new_status = status_for_event(event_type)
                delay = rng.choice([15, 30, 45, 90]) if event_type == "delay" else 0
                locations = LOCATIONS_BY_WAREHOUSE.get(
                    shipment["origin_warehouse_id"], FALLBACK_LOCATIONS
                )
                location = rng.choice(locations)
        
                # Both writes use the same PostgreSQL transaction and the same source schema.
                synchronize_shipment_status(cursor, shipment_id, event_type)
                insert_tracking(cursor, shipment_id, event_type, location, delay)
                shipment["status"] = new_status
            return count
        
        
        def run_fault_bundle(cursor: psycopg.Cursor[Any]) -> tuple[int, int]:
            """Produce the repeatable SHP-008 delay, exception and port disruption."""
            shipment = FAULT_SHIPMENT
            cursor.execute(
                """UPDATE public.shipments
                   SET status = 'delayed', actual_delivery_at = NULL,
                       source_version = source_version + 1, updated_at = now()
                   WHERE shipment_id = %s""",
                (shipment,),
            )
            if cursor.rowcount != 1:
                raise RuntimeError(f"Expected one row for {shipment}; found {cursor.rowcount}.")
        
            insert_tracking(cursor, shipment, "exception", "Port of Rotterdam", 180)
        
            # Deactivate duplicates created by earlier versions of the generator.
            cursor.execute(
                """UPDATE public.disruptions
                   SET active = FALSE
                   WHERE shipment_id = %s
                     AND disruption_type = 'port_congestion'
                     AND description = %s
                     AND active = TRUE
                     AND disruption_id <> %s""",
                (shipment, DEMO_DISRUPTION_DESCRIPTION, DEMO_DISRUPTION_ID),
            )
            # Use a stable key so rerunning the demo does not accumulate active duplicates.
            cursor.execute(
                """INSERT INTO public.disruptions
                   (disruption_id, shipment_id, disruption_type, severity, location, started_at,
                    expected_delay_minutes, active, description)
                   VALUES (%s, %s, 'port_congestion', 'high', 'Port of Rotterdam', now(), 180, TRUE, %s)
                   ON CONFLICT (disruption_id) DO UPDATE SET
                     shipment_id = EXCLUDED.shipment_id,
                     disruption_type = EXCLUDED.disruption_type,
                     severity = EXCLUDED.severity,
                     location = EXCLUDED.location,
                     started_at = EXCLUDED.started_at,
                     expected_delay_minutes = EXCLUDED.expected_delay_minutes,
                     active = TRUE,
                     description = EXCLUDED.description""",
                (DEMO_DISRUPTION_ID, shipment, DEMO_DISRUPTION_DESCRIPTION),
            )
            return 1, 1
        
        
        def execute_once(scenario: str, count: int, rng: random.Random) -> tuple[int, int, int]:
            """Run one committed batch and return tracking, disruption and inventory counts."""
            with connect() as connection, connection.cursor() as cursor:
                inventory_updates = ensure_demo_inventory(cursor)
                if scenario == "baseline":
                    tracking_count = run_baseline(cursor, count, rng)
                    disruption_count = 0
                else:
                    tracking_count, disruption_count = run_fault_bundle(cursor)
            return tracking_count, disruption_count, inventory_updates
        
        
        def main() -> int:
            parser = argparse.ArgumentParser(description=__doc__)
            parser.add_argument(
                "--scenario", choices=("baseline", "fault-bundle"), default="baseline",
                help="baseline creates tracking updates; fault-bundle creates the SHP-008 disruption demo",
            )
            parser.add_argument(
                "--count", type=int, default=12,
                help="tracking rows per baseline run (or per continuous batch)",
            )
            parser.add_argument("--seed", type=int, default=7, help="repeatable random choices for event selection")
            parser.add_argument(
                "--continuous", action="store_true",
                help="repeat baseline batches until Ctrl+C; disabled by default",
            )
            parser.add_argument(
                "--interval-seconds", type=float, default=30.0,
                help="pause between continuous baseline batches (minimum 1 second; default: 30)",
            )
            args = parser.parse_args()
            if args.count < 1 or args.count > 500:
                parser.error("--count must be between 1 and 500")
            if args.interval_seconds < 1:
                parser.error("--interval-seconds must be at least 1")
            if args.continuous and args.scenario != "baseline":
                parser.error("--continuous is supported only with --scenario baseline; fault-bundle is a one-shot scenario")
        
            rng = random.Random(args.seed)
            batch_number = 0
            try:
                while True:
                    batch_number += 1
                    tracking_count, disruption_count, inventory_updates = execute_once(
                        args.scenario, args.count, rng
                    )
                    print(f"Scenario: {args.scenario}" + (f" (batch {batch_number})" if args.continuous else ""))
                    print(f"Inserted tracking events: {tracking_count}")
                    print(f"Inserted disruption events: {disruption_count}")
                    if inventory_updates:
                        print(f"Aligned existing inventory rows for the demo: {inventory_updates}")
                    print("All generated data was committed to PostgreSQL first.")
                    print("Debezium captures those database changes and publishes them to Kafka.")
                    if not args.continuous:
                        return 0
                    print(
                        f"Next batch in {args.interval_seconds:g} seconds. "
                        "Press Ctrl+C to stop continuous generation."
                    )
                    time.sleep(args.interval_seconds)
            except KeyboardInterrupt:
                print("\nContinuous baseline generation stopped cleanly.")
                return 0
            except (KeyError, OSError, psycopg.Error, RuntimeError) as exc:
                print(f"ERROR: {exc}")
                return 1
        
        
        if __name__ == "__main__":
            raise SystemExit(main())


![image](https://github.com/user-attachments/assets/4fefd5a2-4072-4ded-aa8c-e85da1634de9)

Generaremos los eventos de referencia.

Powershell:

          .\.venv\Scripts\python.exe .\generators\generate_logistics_data.py --scenario baseline --count 12 --seed 7

![image](https://github.com/user-attachments/assets/84b452da-a098-48bb-918a-17c2bf11c53a)

Esto genera 12 eventos de seguimiento en los envíos existentes.

El generador también sincroniza el estado correspondiente del envío con el evento de seguimiento generado. Por ejemplo, no se genera un evento de seguimiento de “entregado” para un envío que aún se encuentre en una condición activa de falta de inventario.

El generador verifica y ajusta las cantidades de inventario de demostración cuando es necesario, incluso cuando se reutiliza un volumen de Docker de PostgreSQL existente.


* **Generar el paquete de fallos**

Powershell:

          .\.venv\Scripts\python.exe .\generators\generate_logistics_data.py --scenario fault-bundle


![image](https://github.com/user-attachments/assets/0370857b-8a27-4689-884c-f1ad6e68b9a6)

Este escenario genera un problema logístico deliberado para:

`SHP-008`

Realiza las siguientes operaciones:

* Actualiza el estado del envío a «retrasado».

* Inserta un evento de seguimiento de tipo «excepción».

* Registra un retraso de seguimiento de 180 minutos.

* Crea una interrupción activa de alta gravedad por congestión portuaria en el Puerto de Róterdam.

* El generador utiliza un identificador de interrupción estable y maneja las interrupciones de demostración existentes, de modo que la ejecución repetida del paquete de fallas no acumule registros de demostración activos duplicados.



Ahora, ejecutamos el archivo `wait-for-demo-events.py`

Powershell:

            .\.venv\Scripts\python.exe .\scripts\wait-for-demo-events.py --timeout 30

![image](https://github.com/user-attachments/assets/0dbd4d05-96d6-484d-838e-2527946e2c81)

Esto hace que la espera a que los eventos generados alcancen el nivel Plata.

El script verifica que los registros de seguimiento, los registros de interrupciones y la actualización de envíos retrasados generados para SHP-008 estén visibles en Silver.

El proceso de Gold debe seguir ejecutándose y procesar estas actualizaciones automáticamente. No se requiere ninguna actualización manual de Gold ni ninguna transformación por lotes.


* **Opcional — Ejecutar la generación continua de la línea de base**

La generación continua es opcional. Úsala cuando quieras mostrar los cambios en curso que se producen a lo largo del proceso.

Ejecutar:

          .\.venv\Scripts\python.exe .\generators\generate_logistics_data.py --scenario baseline --continuous --count 4 --interval-seconds 30 --seed 7

Esto genera cuatro eventos de seguimiento por lote y espera 30 segundos antes de iniciar el siguiente lote.

Detén el generador con:

Ctrl + C

El modo continuo solo está disponible para el escenario de línea base. El escenario de paquete de fallas sigue siendo una operación de un solo uso.
Para una demostración controlada, utiliza primero los comandos de línea base y de paquete de fallas de un solo uso. Usa el modo continuo por separado cuando quieras demostrar actualizaciones recurrentes.

______________________________________________________________________________________________________________________________________________________________________________________________________________________

## GOLD LAYER

Inicia el flujo continuo de la Torre de Control Oro

Asegúrate de que el trabajo CDC Plata esté EN EJECUCIÓN antes de iniciar el Oro.

Ejecuta:

          .\scripts\start-gold-stream.ps1


Confirmación esperada:

APROBADO: `atlasflow-gold-control-tower-stream` está EN EJECUCIÓN.


![image](https://github.com/user-attachments/assets/bd7e3a9f-eb9f-4de8-9c76-90b8699eb664)

El script:

* Verifica que el trabajo de normalización de CDC de Silver esté en ejecución.

* Crea la tabla Iceberg de Gold con clave.

* Envía la transformación SQL de streaming de Gold.

* Verifica el estado del trabajo de Flink.


La tabla Gold es:

`atlasflow.gold.shipment_control_tower`

Gold lee el historial existente de CDC de Silver y continúa procesando los nuevos registros de CDC añadidos.

Dentro de su consulta de streaming, Gold crea vistas temporales para identificar los registros válidos más recientes de clientes, pedidos, envíos, transportistas, inventario, seguimiento e interrupciones.

Combina la información del estado actual a nivel de envío y escribe continuamente actualizaciones con clave en Iceberg utilizando el `shipment_id`.

**¿Por qué Gold lee directamente el historial de CDC de Silver?**

La tabla Silver es un historial de CDC de solo apéndice. La consulta de transmisión de Gold utiliza ese historial para reconstruir el estado actual a medida que llegan nuevos registros de origen. Esto evita tener que mantener otro conjunto de tablas físicas de estado actual de Silver.

En este punto, los tres trabajos de Flink de ejecución prolongada deberían ser:

| Flink job |	Expected state |
|-----------|----------------|
| `atlasflow-bronze-cdc` | RUNNING |
| `atlasflow-silver-cdc-normalize` | RUNNING |
|`atlasflow-gold-control-tower-stream` |	RUNNING |

Puedes verificar los trabajos en la interface de usuario de flink 

http://localhost:8081


![image](https://github.com/user-attachments/assets/5da8c4c1-40e5-42f5-803f-1f9e00655b1a)

<br><br>

![image](https://github.com/user-attachments/assets/01f70a15-128d-4eb4-9f78-b9b5e9801b15)

<br><br>

![image](https://github.com/user-attachments/assets/6ba9b742-a8d8-46b6-8e8e-11a7de011e9b)

* **Conecta Superset a Trino**

Abre:

* http://localhost:8088

* Inicia sesión con:

* Nombre de usuario: SUPERSET_ADMIN_USERNAME del archivo .env

* Contraseña: SUPERSET_ADMIN_PASSWORD del archivo .env

Crea una conexión a la base de datos:

* Ve a Settings → Database Connections 

* Selecciona Trino.

Utiliza la siguiente URI de SQLAlchemy:

trino://atlasflow@trino:8080/atlasflow/gold

El nombre de host trino es el nombre de host del servicio de Docker Compose. No lo reemplaces por localhost dentro de la conexión de Superset.

![image](https://github.com/user-attachments/assets/f3d8695d-e4ab-4008-88e5-dd7084434206)

<br><br>

![image](https://github.com/user-attachments/assets/09a1acee-f492-4eb2-99ea-cc9ed98bc6b4)

<br><br>

![image](https://github.com/user-attachments/assets/0d098bf0-f8d3-4af0-ace2-b0e23853a182)

Luego, haces clic en Test connection y, connet (esquina inferior derecha)

![image](https://github.com/user-attachments/assets/a865ee9c-6f53-4050-8726-e216778ff821)

1.	Hacemos clic en dataset.

2.	Clic en el botón +Database.

![image](https://github.com/user-attachments/assets/5fea3536-92fb-44dc-b90e-1951a14b765f)

3.	Hacemos clic en create and explore dataset (esquina inferior derecha).
   
![image](https://github.com/user-attachments/assets/493fd1d5-18a6-4445-837d-625d36b982b1)

4.	Hacemos clic en datasets

5.	Hacemos clic en editar.

![image](https://github.com/user-attachments/assets/5dfadd6e-ad75-47a6-b7b8-4b7e83c99ede)

* **Crear métricas del tablero**

Las siguientes métricas se pueden agregar a la sección «Métricas» del conjunto de datos.

| Metric | SQL expression |
|--------|----------------|
| total_shipments |	COUNT(DISTINCT shipment_id) |
| high_risk_shipments |	SUM(CASE WHEN risk_level = 'HIGH' THEN 1 ELSE 0 END) |
| inventory_shortage_shipments |	SUM(CASE WHEN inventory_shortage_flag = TRUE THEN 1 ELSE 0 END) |
| active_disruption_links | SUM(COALESCE(active_disruption_count, 0)) |

`active_disruption_links` representa la suma de los recuentos de interrupciones asociados a las filas de envíos, no necesariamente el número de incidentes de interrupción únicos a nivel global.

![image](https://github.com/user-attachments/assets/e29db0f5-2246-4b05-8d9a-5ae27798dfe2)

6.	Hacemos clic en + Add item
   
![image](https://github.com/user-attachments/assets/eab2e95f-c385-4c8a-a9c0-14efb53c12cd)

<br><br>

![image](https://github.com/user-attachments/assets/7f20b8b6-8fe7-44b9-831e-33b34c469e8a)

<br><br>

![image](https://github.com/user-attachments/assets/13789d19-f5e3-43d4-997e-c7c94a6290db)


Nuevamente hacemos clic en edit para agregar una nueva métrica.

![image](https://github.com/user-attachments/assets/8693b8d8-6a73-4c33-838e-8a3b4fe8953f)

<br><br>

![image](https://github.com/user-attachments/assets/8caee7b6-ff48-48c1-9803-2b174c0373f4)

<br><br>

![image](https://github.com/user-attachments/assets/062e866d-b700-44b0-a842-0c38fa5ddc75)

<br><br>

![image](https://github.com/user-attachments/assets/49082ddf-e2ae-4007-8f89-4158130b9165)

Observación: editar siempre la métrica con el mismo nombre que la etiqueta, en este caso.

![image](https://github.com/user-attachments/assets/f56b56e8-a089-4437-bd65-c34b4f0595f5)

 Y así, repetimos los mismos pasos para siguientes métricas.	

________________________________________________________________________________________________________________________________________________________________________________________________________________________________________

#### CREACION DE GRAFICOS

Hacemos clic en chart y luego en +chart

![image](https://github.com/user-attachments/assets/4711ddab-040d-4936-866d-5c372a9c5cc8)

<br><br>

![image](https://github.com/user-attachments/assets/b1abf301-a3d0-46dd-8598-066257a41893)

<br><br>

![image](https://github.com/user-attachments/assets/9f76db68-fc2a-4b6c-a7ea-80ab6f051b21)

<br><br>

![image](https://github.com/user-attachments/assets/2c74790f-7ab2-478c-9f05-15547afc3f40)

<br><br>

![image](https://github.com/user-attachments/assets/06002409-5a47-46cf-933d-8b839df9b467)

Ya en customize personalizas el grafico.

![image](https://github.com/user-attachments/assets/7df3267a-7fa7-4867-921d-ad75a9ca300c)


Luego de terminal la personalización, hacemos clic en Update chart y luego en Save para agregar el titulo o encabezado del gráfico.

Y repetimos el mismo proceso para los siguientes gráficos.

![image](https://github.com/user-attachments/assets/8656d463-aff3-40d2-86e3-f943672d00f2)

<br><br>

![image](https://github.com/user-attachments/assets/435dc4e4-a152-4b56-9634-5992ad6fe1b1)

<br><br>

![image](https://github.com/user-attachments/assets/48566748-584e-4d98-81fb-96caba4bc4ac)

<br><br>

![image](https://github.com/user-attachments/assets/318cf62c-18b6-4796-b610-95a82cea81b9)

<br><br>

![image](https://github.com/user-attachments/assets/0e8bddb0-e7cd-41ba-bbbc-ba8b6945294c)

<br><br>

![image](https://github.com/user-attachments/assets/6ef57928-c530-4ccc-8cb2-599369bb8dbc)

<br><br>

![image](https://github.com/user-attachments/assets/af57bc01-01b1-4853-9b20-8f16222a24de)

<br><br>

![image](https://github.com/user-attachments/assets/4e059a0d-9153-4ff5-9ab1-10cb9c4ca450)

<br><br>

![image](https://github.com/user-attachments/assets/3666d2ab-4c2c-4314-acfd-25e9206992c7)

<br><br>

![image](https://github.com/user-attachments/assets/6ca61788-5256-4bd3-9967-78de1374889f)

<br><br>

![image](https://github.com/user-attachments/assets/6b443fc8-859c-4bdc-9c6e-b1f22a8c0761)

<br><br>

![image](https://github.com/user-attachments/assets/3cc4b2fc-b9cb-4651-81ce-41699b22c449)

Finalmente, damos clic en Dashboard y luego en + Dashboard

![image](https://github.com/user-attachments/assets/42e195fc-4207-4f6c-bf76-57ac9f54e7dd)

